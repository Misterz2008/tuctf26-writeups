# [Web] MedGraph Reloaded

**TL;DR:** A medical records app exposed a GraphQL API whose authorization only checked the top-level query. From my own low-privilege account I walked `userData → referrals → specialist → patients → caseNotes` and read other patients' notes, including the flag.

**Challenge description**

MedGraph Reloaded (medium, 50 pts) was a small medical portal. You log in with the demo account the challenge page provides (username `demo`), see your own profile and your referral history, and everything is fetched from a single GraphQL endpoint.

This was the challenge where I learned what GraphQL actually is. Before TUCTF26 I did not know there were databases other than SQL, and "one URL that takes a query and returns JSON" was a new idea to me.

**Recon**

With Burp Suite proxying the browser, I logged in and clicked through the app. Every page produced a `POST` to the same path, `/graphql`, with a JSON body:

```http
POST /graphql HTTP/1.1
Content-Type: application/json

{"query":"query { userData { id name age medicalHistory } }"}
```

So there was no `/api/user/1` to increment and no ID to tamper with. The whole application surface was one endpoint and a schema, which is the part I had to learn during the event.

Introspection answered the rest:

```graphql
query {
  __schema {
    types { name fields { name type { name kind ofType { name } } } }
  }
}
```

**Solution**

1. Read the schema. Introspection returned the root queries (`userData`, `patient`, `allPatients`, `doctor`, `allDoctors`) and the object types that mattered:

```graphql
type ViewerType {
  id: ID
  name: String
  age: Int
  medicalHistory: String
  referrals: [ReferralType]
}

type ReferralType {
  id: ID
  reason: String
  specialist: SpecialistType
}

type SpecialistType {
  id: ID
  name: String
  department: String
  patients: [PatientType]
}

type PatientType {
  id: ID
  name: String
  age: Int
  medicalHistory: String
  caseNotes: String
}
```

*Why: without the schema I would have been guessing field names; with it, the graph is explicit.*

2. Confirm the boundary. My own flat query returned my record and nothing else:

```graphql
{ userData { name age medicalHistory referrals { reason } } }
```

`caseNotes` is not on `ViewerType`, so the app never shows me notes about myself. That looked like a well-built permission model. *Why: I needed to know what the normal path returns before trying to leave it.*

3. Follow the graph instead of the page. The front end never asks for `specialist { patients { caseNotes } }`, but the schema allows it, because `ReferralType.specialist` resolves to a full `SpecialistType`, and `SpecialistType.patients` resolves to full `PatientType` objects. *Why: a resolver returns the object it was given, so each extra level is a new authorization decision, and one of them was missing.*

4. Send the nested query:

```graphql
{
  userData {
    referrals {
      reason
      specialist {
        name
        department
        patients {
          name
          age
          caseNotes
        }
      }
    }
  }
}
```

5. The response contained the patients of my specialist, with full `caseNotes`. Those records have nothing to do with my referral. One of those notes held the flag. *Why: the leak is at field level, so the data arrives inside a perfectly valid response that the app itself would never request.*

**Flag**

`TUCTF{...}`

**What I learned**

- GraphQL has one endpoint and one schema. Recon means introspection, not URL guessing.
- Authorization has to exist in every resolver. A check on `userData` protects `userData` and nothing below it.
- I can now send a query by hand: build the JSON body, keep the session cookie, and read the JSON response in Burp. That was new to me on day one.

**Tools used**

Browser, Burp Suite (Proxy and Repeater), GraphQL introspection.

**Defender's view**

Field-level authorization must be enforced per resolver, not once at the entry point: `SpecialistType.patients` should verify that the requesting viewer is allowed to see that specialist's patients. Introspection should be disabled or restricted in production, and query depth and complexity limits would make long walks like this one visible. Logging full query documents would have shown a request shape no real page ever sends.
