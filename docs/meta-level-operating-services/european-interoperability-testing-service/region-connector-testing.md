---
title: Testing a Region Connector
order: 1
---

This guide is for **implementers of a region connector** who want to run the RM-METER conformance tests,
deployed on the INSIEME Interoperability Test Bed (ITB), against their own system.
It covers the whole path: test account, conformance statement, preparing your system, and running the tests
interactively in the web UI or automated through the ITB REST API.

Only the **Region Connector** viewpoint of RM-METER is covered here. The Eligible Party and Smart Metering
System viewpoints are documented separately.

---

## 1. What is tested

The RM-METER region connector suites implement procedures of the INSIEME reference model
[T4.2-01 Access to metering and consumption data](https://architecture.insieme.energy/reference-models/regulated-domain/T4-2_01-access-to-metering-and-consumption-data/T4-2_01-access-to-metering-and-consumption-data.html).
In every test your system plays the **Region Connector** (the System Under Test, SUT). The ITB plays the
**Eligible Party**: it reads permission market documents and validated historical data from your system, and
sends termination requests to it.

| Test suite (ITB identifier) | Procedure | Test cases |
|---|---|---|
| `RM-METER-2EligblePartyValidatedHistoricalDataAccessTestSuite` | 2 – Access to validated historical metering and consumption data | 7 |
| `RM-METER-3TerminationOfServiceByAnEligiblePartyToRegionConnectorTestSuite` | 3 – Termination of service by an eligible party | 4 |
| `RM-METER-4RevocationOfAnActivePermissionByTheFinalCustomerToRegionConnectorTestSuite` | 4 – Revocation of an active permission by the final customer | 2 |

The ITB **observes** the permission process. It does not create permission requests and does not act as the
final customer or permission administrator. For each test **you** start a permission request in your system
and drive it to the state the test expects (accepted, rejected, revoked, …). The ITB then checks the status
updates your system publishes. See [section 5](#5-test-case-reference) for what each test expects.

---

## 2. Get a test account

The hosted test bed runs at **<https://testing.insieme.energy/ui>**.

1. **Request an account** from the INSIEME test bed team. <!-- TODO: add the contact address / registration link -->
   You get an **organisation** in the INSIEME community and a user account with the
   *organisation administrator* role.
2. **Log in** at <https://testing.insieme.energy/ui> and change your initial password if asked.
3. **Create a system** (*My organisation → Systems → Create system*). A system represents your region
   connector implementation, e.g. short name `RC-AT`, full name `Region Connector Austria (ACME)`, plus a version.
   You can create several systems, e.g. one per release you want to test.

---

## 3. Create the conformance statement

A conformance statement links your system to the actor it implements. Tests can only be run through one.

1. Open your system and select *Manage Tests → Create statement*.
2. Select the RM-METER specification and the actor **Region Connector** (`RegionConnector`).
   Do **not** select *Eligible Party*: that is the ITB's role in these suites.
3. Confirm. The statement now lists the three test suites from [section 1](#1-what-is-tested), with all test
   cases in state *Not tested*.

You do not need to configure any system or statement properties. Every value specific to your system is
passed to each test case as an input when you start it ([section 6](#6-run-the-tests-interactively-web-ui)).

### API keys (only needed for automation)

To start tests through the REST API you need three keys. Copy them from the UI:

| Key | Where to find it | Used as |
|---|---|---|
| Organisation API key | *My organisation → Organisation details* | `ITB_API_KEY` HTTP header |
| System API key | *Systems → your system → System details* | `system` in the request body |
| Actor API key | Your conformance statement's details (*API keys* section; it identifies the *Region Connector* actor) | `actor` in the request body |

If an API key field is missing, the REST API has not been enabled for your organisation. Ask the test bed team.

Treat these keys like passwords. Anyone who has them can run tests as your organisation.

---

## 4. Prepare your system

### 4.1 Network reachability

The ITB calls **your** endpoints from the hosted test bed. Every endpoint you enter must therefore be
reachable **from the public internet** (or from the test bed network, if you have agreed on a different
setup with the test bed team).

- Use a public hostname. `localhost`, `127.0.0.1`, private IPs and Docker service names do not work.
- Use HTTPS with a certificate the ITB trusts (a public CA such as Let's Encrypt).
- The ITB does not send authentication headers. Either leave the test endpoints unauthenticated, or protect
  them by other means (IP allow-listing, a dedicated test deployment, a secret in the URL path or query string).

### 4.2 Endpoints your system must expose

The tests use the EDDIE CIM **v0.82** document formats. If your region connector runs inside the
[EDDIE framework](https://github.com/eddie-energy/eddie) with the **REST outbound connector** enabled, the
endpoints below already exist (paths under `/outbound-connectors/rest/cim_0_82/`).

| Purpose | Method | Contract | Used by |
|---|---|---|---|
| **Permission market documents** (polling) | `GET` | `Accept: application/xml`. Returns a `<PermissionMarketDocuments>` element that contains one `Permission_Envelope` per status change. Must be filterable to **exactly one permission** (EDDIE: `…/permission-md?permissionId=<id>`). | non-streaming tests of suites 2, 3, 4 |
| **Permission market documents** (streaming) | `GET` | Server-Sent Events, `Accept: application/vnd.eddie.energy.sse+xml`. Each SSE `data` field is one `Permission_Envelope` (XML). Envelopes of other connections are allowed; the ITB filters them out by `connectionid`. (EDDIE: `…/permission-md`) | `*StreamingTest` cases |
| **Termination** | `POST` | `Content-Type: application/xml`. Accepts a `Permission_Envelope` termination document and responds **`202 Accepted`**. (EDDIE: `…/termination-md`) | suite 3 |
| **Validated historical data** | `GET` | `Accept: application/xml`. Returns the `ValidatedHistoricalData_Envelope` documents of exactly one permission (EDDIE: `…/validated-historical-data-md?permissionId=<id>`). | `validatedHistoricalDataTest` |

All documents are validated against the EDDIE CIM v0.82 XSDs:

- Permission: [`Permission_Envelope_2024-06-21T11.51.02.xsd`](https://raw.githubusercontent.com/eddie-energy/eddie/main/cim/src/main/schemas/cim/xsd/v0_82/pmd/Permission_Envelope_2024-06-21T11.51.02.xsd)
  (namespace `http://www.eddie.energy/Consent/EDD02/20240125`)
- Validated historical data: [`ValidatedHistoricalData_MarketDocument_2024-06-21T12.10.53.xsd`](https://raw.githubusercontent.com/eddie-energy/eddie/main/cim/src/main/schemas/cim/xsd/v0_82/vhd/ValidatedHistoricalData_MarketDocument_2024-06-21T12.10.53.xsd)

The status of a permission is read from
`Permission_Envelope/…/MktActivityRecord/description` (e.g. `CREATED`, `ACCEPTED`). The connection ID is read from
`Permission_Envelope/MessageDocumentHeader/MessageDocumentHeader_MetaInformation/connectionid`.

### 4.3 Be able to drive a permission through each outcome

For every test you need a **fresh permission request** in your system and a way to make it end in the state
the test expects. With a real permission administrator this means a test final customer who accepts or
rejects the request, a request the permission administrator considers invalid, and so on. With a simulated
or sandbox permission administrator you trigger these outcomes yourself.

For each permission request, write down:

- the **permission ID** (non-streaming tests)
- the **connection ID** (streaming tests)
- your region connector's **ID**, i.e. the value it writes to `MktActivityRecord/type` (e.g. `at-eda`)
  (termination tests)

### 4.4 Timing

The ITB waits only a limited time for each status:

| Mode | Waiting behaviour |
|---|---|
| Polling tests | Up to **10 attempts, 5 s apart (~50 s)** for each expected final status |
| Streaming tests | At most **60 s between two consecutive SSE messages**, otherwise the test fails |

If your permission administrator is slower than this (e.g. a real customer has to click a link), finish the
permission flow **first** and start the polling test afterwards. The polling endpoint returns the whole
history, so it does not matter when the test starts.

For streaming tests the ITB must see **every** status update of the permission, including `CREATED`.
Either start the test session first and then create the permission request, or make sure your SSE endpoint
replays the earlier events of the connection when the ITB subscribes.

---

## 5. Test case reference

**Status sequence** below means: every listed status must appear in the permission's history.
`CREATED`, `SENT_TO_PERMISSION_ADMINISTRATOR` and the final status must appear **exactly once**. `VALIDATED`
(and `REQUIRES_EXTERNAL_TERMINATION`) must appear **at least once**. The final status ends the test.

### Suite 2 – `RM-METER-2EligblePartyValidatedHistoricalDataAccessTestSuite`

| Test case | Mode | Inputs | Your action | Expected status sequence |
|---|---|---|---|---|
| `permissionRequestAcceptedTest` | poll | `permissionRequestEndpoint` | Final customer **accepts** | CREATED → VALIDATED → SENT_TO_PERMISSION_ADMINISTRATOR → **ACCEPTED** |
| `permissionRequestRejectedTest` | poll | `permissionRequestEndpoint` | Final customer **rejects** | CREATED → VALIDATED → SENT_TO_PERMISSION_ADMINISTRATOR → **REJECTED** |
| `permissionRequestInvalidTest` | poll | `permissionRequestEndpoint` | Permission administrator marks the request **invalid** | CREATED → VALIDATED → SENT_TO_PERMISSION_ADMINISTRATOR → **INVALID** |
| `permissionRequestAcceptedStreamingTest` | SSE | `permissionRequestStreamingEndpoint`, `connectionId` | as *Accepted* | as *Accepted* |
| `permissionRequestRejectedStreamingTest` | SSE | `permissionRequestStreamingEndpoint`, `connectionId` | as *Rejected* | as *Rejected* |
| `permissionRequestInvalidStreamingTest` | SSE | `permissionRequestStreamingEndpoint`, `connectionId` | as *Invalid* | as *Invalid* |
| `validatedHistoricalDataTest` | poll | `permissionRequestEndpoint`, `startDate`, `endDate`, `validatedHistoricalDataMarketDocumentEndpoint` | Accepted permission for historical data whose data is fully delivered | Permission reaches **FULFILLED**; then the VHD checks below |

`validatedHistoricalDataTest` additionally checks the validated historical data:

- `startDate` / `endDate` are ISO dates (`YYYY-MM-DD`), both **inclusive**. Use the period of the permission request.
- The document periods and time series periods together must cover `startDate`–`endDate` **without gaps or
  overlaps**.
- Every period must have a valid resolution and a complete point list without duplicate positions.

### Suite 3 – `RM-METER-3TerminationOfServiceByAnEligiblePartyToRegionConnectorTestSuite`

The ITB waits until the permission is `ACCEPTED`. It then POSTs this termination document to your termination
endpoint and expects **`202`**:

```xml
<Permission_Envelope xmlns="http://www.eddie.energy/Consent/EDD02/20240125">
  <Permission_MarketDocument>
    <mRID>{permissionId}</mRID>
    <type>Z01</type>
    <PermissionList><Permission>
      <MktActivityRecordList><MktActivityRecord><type>{mktActivityRecordType}</type></MktActivityRecord></MktActivityRecordList>
      <ReasonList><Reason><code>Z03</code></Reason></ReasonList>
    </Permission></PermissionList>
  </Permission_MarketDocument>
</Permission_Envelope>
```

| Test case | Mode | Inputs | Your action | Expected status sequence |
|---|---|---|---|---|
| `terminationRequestToRegionConnectorTest` | poll | `permissionId`, `permissionRequestEndpoint`, `terminationEndpoint`, `mktActivityRecordType` | Accepted permission that your region connector terminates directly | CREATED → VALIDATED → SENT_TO_PERMISSION_ADMINISTRATOR → ACCEPTED → **TERMINATED** |
| `terminationRequestWithExternalTerminationToRegionConnectorTest` | poll | same as above | Accepted permission that must be terminated at the permission administrator; the external termination succeeds | … → ACCEPTED → TERMINATED → REQUIRES_EXTERNAL_TERMINATION → **EXTERNALLY_TERMINATED** |
| `terminationRequestStreamingTest` | SSE | `permissionRequestStreamingEndpoint`, `connectionId`, `terminationEndpoint`, `permissionId`, `mktActivityRecordType` | as the first case | as the first case |
| `terminationRequestWithExternalTerminationStreamingTest` | SSE | same as above | as the second case | as the second case |

### Suite 4 – `RM-METER-4RevocationOfAnActivePermissionByTheFinalCustomerToRegionConnectorTestSuite`

| Test case | Mode | Inputs | Your action | Expected status sequence |
|---|---|---|---|---|
| `revocationRequestToRegionConnectorTest` | poll | `permissionId`, `permissionRequestEndpoint` | Final customer accepts, then **revokes** the permission at the permission administrator | CREATED → VALIDATED → SENT_TO_PERMISSION_ADMINISTRATOR → ACCEPTED → **REVOKED** |
| `revocationRequestStreamingTest` | SSE | `permissionRequestStreamingEndpoint`, `connectionId` | as above | as above |

### Input summary

| Input | Example (EDDIE deployment at `https://rc.example.org`) |
|---|---|
| `permissionRequestEndpoint` | `https://rc.example.org/outbound-connectors/rest/cim_0_82/permission-md?permissionId=<permissionId>` |
| `permissionRequestStreamingEndpoint` | `https://rc.example.org/outbound-connectors/rest/cim_0_82/permission-md` |
| `terminationEndpoint` | `https://rc.example.org/outbound-connectors/rest/cim_0_82/termination-md` |
| `validatedHistoricalDataMarketDocumentEndpoint` | `https://rc.example.org/outbound-connectors/rest/cim_0_82/validated-historical-data-md?permissionId=<permissionId>` |
| `permissionId` | ID of the permission request in your system |
| `connectionId` | connection ID you used when creating the permission request |
| `mktActivityRecordType` | your region connector ID, e.g. `at-eda` |
| `startDate`, `endDate` | `2025-07-30`, `2026-10-31` |

---

## 6. Run the tests interactively (web UI)

This is the easiest way to start.

1. Prepare the permission request for the test case as described in [section 5](#5-test-case-reference).
2. In the ITB, open your system's conformance statement for *Region Connector*.
3. Expand the test suite and click the run icon next to a test case (or *Execute tests* to run the whole suite
   one after another).
4. When the session starts, a dialog asks for the inputs of the test case. Enter the endpoints and IDs and
   click *OK*.
5. Follow the progress in the execution diagram. Each step turns green or red. Click a step to see its report:
   the HTTP request and response, the XSD and Schematron results, and the exact assertion that failed.
6. When all steps are green, the test case is marked *Success* in the conformance statement.

You can repeat a test as often as you like. The conformance statement always shows the latest result. Earlier
sessions remain available under *Test history*, where you can also download PDF or XML reports.

---

## 7. Run the tests automatically (REST API)

For regression testing or CI you can start sessions headlessly and pass the inputs in the request. The
interactive dialog is then skipped.

Base URL: `https://testing.insieme.energy/ui/api/rest`
(OpenAPI: `GET /ui/api/rest`, Swagger UI: `/ui/api/rest/swagger`)

### 7.1 Start a session

```sh
export ITB=https://testing.insieme.energy/ui/api/rest
export ORG_KEY=...      # organisation API key
export SYSTEM_KEY=...   # system API key
export ACTOR_KEY=...    # actor API key of your conformance statement

SUITE=RM-METER-2EligblePartyValidatedHistoricalDataAccessTestSuite
CASE=permissionRequestAcceptedTest
PERMISSION_ID=...       # the permission you just drove to ACCEPTED

jq -n --arg system "$SYSTEM_KEY" --arg actor "$ACTOR_KEY" --arg ts "$SUITE" --arg tc "$CASE" \
      --arg endpoint "https://rc.example.org/outbound-connectors/rest/cim_0_82/permission-md?permissionId=$PERMISSION_ID" '
{
  system: $system,
  actor: $actor,
  testSuite: [$ts],
  testCase: [$tc],
  waitForCompletion: true,
  maximumWaitTime: 300000,
  inputMapping: [
    { testSuite: [$ts], testCase: [$tc],
      input: { name: "permissionRequestEndpoint", value: $endpoint, embeddingMethod: "STRING", type: "string" } }
  ]
}' | curl -sS -X POST "$ITB/tests/start" \
       -H "ITB_API_KEY: $ORG_KEY" -H "Content-Type: application/json" -d @-
```

Response:

```json
{ "createdSessions": [ { "testSuite": "RM-METER-2…", "testCase": "permissionRequestAcceptedTest",
                         "session": "8c1f…", "completed": true } ] }
```

- Add one `inputMapping` entry for each input the test case needs ([section 5](#5-test-case-reference)). The
  input `name` must match exactly.
- `completed: true` only means the session has finished, **not** that it passed. Query the status for the result.
- Without `waitForCompletion` the call returns immediately. You then poll the status yourself.

### 7.2 Get the result

```sh
curl -sS -X POST "$ITB/tests/status" -H "ITB_API_KEY: $ORG_KEY" -H "Content-Type: application/json" \
     -d '{"session": ["8c1f…"], "withLogs": true}' | jq '.sessions[] | {session, result}'
```

`result` is `SUCCESS`, `FAILURE` or `UNDEFINED` (still running). Set `"withReports": true` to also get the
XML test report, which shows the failed assertion. `GET $ITB/tests/report/<session>` returns the same report
for a finished session.

### 7.3 Scripting a full run

Each test case needs its own fresh permission request. A run script therefore does the following for every
test case:

1. Create a permission request in your system and drive it to the expected outcome (or start the session
   first for streaming tests, see [section 4.4](#44-timing)).
2. Call `tests/start` with the permission's IDs and your endpoints as `inputMapping`.
3. Call `tests/status` and fail the job on any result other than `SUCCESS`.

`examples/simulation-region-connector/run-tests.sh` (together with `examples/run-test.sh`) in this repository
does this for the EDDIE simulation region connector and shows the inputs for all 13 test cases. Replace the
simulation scenario call with the steps that create the permission request in your system.

Do **not** run several test cases in parallel against the same streaming endpoint unless every test uses a
different connection ID.

---

## 8. Troubleshooting

| Symptom | Likely cause |
|---|---|
| HTTP step fails with *connection refused*, *unknown host* or a TLS error | Endpoint not publicly reachable, or its certificate is not trusted ([4.1](#41-network-reachability)) |
| *Verify that only one permission request is contained* fails | The polling endpoint returns more than one permission. Filter by `permissionId` |
| *Validate … against the Permission_Envelope XSD* fails | Document does not conform to CIM v0.82. Open the step report for the line and the element |
| Schematron step fails with *X must occur exactly once* | A status is missing, duplicated, or the final status is not the expected one |
| Polling test fails after ~50 s without reaching the final status | The permission did not reach the expected state in time. Finish the flow first, then start the test |
| Streaming test fails with a receive timeout | No SSE message for 60 s, wrong `connectionId`, or `CREATED` was emitted before the ITB subscribed |
| *Termination request was not received* | Termination endpoint did not answer `202`, e.g. because `mktActivityRecordType` does not match your region connector ID or the permission ID is unknown |
| `validatedHistoricalDataTest` reports gaps, overlaps or boundary errors | VHD does not exactly cover `startDate`–`endDate` (both inclusive), or the points do not match the resolution |
| REST call returns `401`/`403` | Wrong key in `ITB_API_KEY` (it must be the **organisation** key), or the REST API is not enabled for your organisation |
| *No conformance statement matched* | `system`/`actor` keys do not belong to the same statement, or the statement was not created for *Region Connector* |

If a failure looks like a problem with the test itself, contact the test bed team. Include the **session ID**
(shown in the UI and returned by `tests/start`) and the XML report.
