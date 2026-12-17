# Changelog

## Unreleased

## 1.0.0 (2026-12-17)

- First stable release. From 1.0.0, a breaking change needs a new major version (README: versioning).
- **Breaking:** `request.outcome_resolved` is removed from the webhook endpoint event types; it could not fire.
- The request status description says that a write whose submission was not confirmed shows `outcome_unknown` and changes only when the connection confirms the request; it no longer becomes `failed` because the connection has no record of it. API responses no longer carry `recovered` or `recoveredObjectId`, the waiting reason `write_recovery_pending` is now `earlier_write_unknown`, and the error code `QBD_COMPANY_FILE_MISMATCH` is removed. See the API changelog.
- `search_docs` returns the documentation section that answers the question, titled "Page > Heading", and ranks long pages by how relevant they are, not by how often they repeat common words.
- The server instructions and the `invoke_api_endpoint` description no longer say QuickBooks must be open: with unattended access the Web Connector opens it. README: the verification prompt asks for five customers from the named file, and the troubleshooting entry says when to leave the company file open.
- No tool text or result tells the agent to resend a pending or unknown write. The `idempotency_key` argument says to omit it for a new key and pass the original key with identical input only for an allowed retry within seven days. A lost response says to check the request log and verify the outcome, because a repeat can apply the write if the first attempt never arrived. Pending and unknown results say "Do not resend" and keep the key for reference. `invoke_api_endpoint` notes that Sample company is simulated, and the README lets a test project start with Sample company without Windows setup.
- An unknown write outcome no longer says the API will not find out; without a request ID it points at `requests.list`. A failed or non-JSON write response says not to resend, and to check the request log for a QuickBooks write or the affected resource for a platform change. README: one key rule (the original key with identical input, only for an allowed retry within seven days), never resend a pending or unknown write, and the request log lists queued QuickBooks requests.
- A write refused because a record is in use no longer says other records use the object. With an `idempotency_key` it is handled before any retry guidance, whatever its `retryable` flag: for a single write, while the key is retained in the same scope, the original key replays the refusal; for a batch or passthrough set the key covers the entire request. Check the request and the record before deciding on a new operation.
- A record lock on the API's own check read before a write (`details.helperRequestId`) no longer gets the keyed replay guidance, and its error text leaves out the catalog's replay rule: this check failed before this attempt submitted the write, so the guidance says to check any earlier request and the record in QuickBooks, because a repeat could run the write, and to get confirmation before any write.

## 0.12.5 (2026-12-08)

- The `invoke_api_endpoint` description says to send the same `limit` with `cursor`: the cursor does not remember the page size, and a page without `limit` holds up to 150 records.

## 0.12.4 (2026-12-08)

- On a read-only connection (the `/read-only` URL, a Read-only sign-in, `--read-only`, or a read-only key), `invoke_api_endpoint` is annotated `readOnlyHint: true`: writes are hidden and refused there, and clients that run read-only tools without asking, such as `codex exec`, can call it. On a read and write connection it stays `readOnlyHint: false`.

## 0.12.3 (2026-12-02)

- Documentation only, no behavior change: the auth session tool descriptions of the link expiry and the expiry time say that opening a setup link keeps it usable for at least 24 hours, so a setup in progress does not expire. See the API changelog.

## 0.12.2 (2026-11-24)

- Released in lockstep with the other Desktop Accounting API packages; no entries for this package.

## 0.12.1 (2026-11-21)

- The server also speaks MCP 2026-07-28, next to 2025-11-25 and earlier, which work as before. A request whose `params._meta` names `io.modelcontextprotocol/protocolVersion` `2026-07-28` (with `io.modelcontextprotocol/clientCapabilities`) is answered without `initialize`: `server/discover` returns the supported versions, capabilities and instructions; results carry `resultType` `complete` and the server's name and version in `_meta`, and `server/discover` and `tools/list` carry `ttlMs` and `cacheScope` `private`. Over Streamable HTTP, the `MCP-Protocol-Version`, `Mcp-Method` and, for `tools/call`, `Mcp-Name` headers must match the body (`400`, `-32020` otherwise), and an unknown method of such a request answers `404`. A JSON-RPC batch naming 2026-07-28 in any message is refused whole (`-32600`). An unsupported version, in the header or in `_meta`, answers `-32022` with `data.supported` listing every version and the request's `id` (over HTTP still `400`; the code was `-32000`). Over stdio, a request cancelled with `notifications/cancelled` gets no response.
- On QuickBooks lists, tool descriptions of `updatedAfter` and `updatedBefore` (1970-01-02 to 2037-12-31), `transactionDateFrom` (up to 2037-12-31) and `transactionDateTo` (from 1970-01-01) state these limits and that the start must not be after the end. A date filter QuickBooks Desktop refuses still returns `422 QBD_REQUEST_ERROR`; when the filters sent explain it, its message, `param` and `details.reason` name the filter. See the API changelog.

## 0.12.0 (2026-11-21)

- End user and connection results include `simulated`: `true` for the hosted sample company, which answers from recordings of real QuickBooks Desktop; `false` for a company file connected through the Web Connector.
- Tools pass on the new error code `SAMPLE_COMPANY_UNSUPPORTED` (422): the sample company has no recorded answer for the request. `details.element` names the qbXML element, and `details.detail` says what works, when the request has a working alternative. The message often says what works. Nothing changes. See the API changelog.
- Tool descriptions correct three QuickBooks behaviors: a bill's `openAmount` is the vendor's open balance and `amountDue` the bill's total; `updatedAfter` and `updatedBefore` on customers, vendors, accounts and items match a record's last edit or last change; inventory items compare the last edit only.

## 0.11.1 (2026-11-17)

- No functional change for package users. The shared server code gained optional settings that only the hosted server uses for AI tool sign-ins; the stdio server never sets them, and secret keys behave as before.

## 0.11.0 (2026-11-10)

- A list page too large for one tool result comes in parts, and no row is skipped. For a QuickBooks list, `nextCursor` first holds an MCP cursor (`mcp1.`) that returns the rest of the same page from its stored request result; the API's own `nextCursor` comes with the page's last rows. A platform list (end users, requests, webhooks) is read again with a smaller `limit`, so its `nextCursor` continues right after the last row shown. The note under the result says how many rows of the page remain and how to get them.
- Every per-operation QuickBooks list tool declares `cursor` in its input schema, also for a list without a cursor of its own, so strict clients can send the `mcp1.` cursor. A large list page read through `requests.retrieve` (the next step after a `504`) also comes in parts. An `mcp1.` cursor works only for the end user its page was read for; for another end user the tool answers with an error.
- `list_end_users` says when it stopped after 1,000 end users and more exist, and takes `cursor` to read the next 1,000. Before, a search could answer with no match when the end user was past the first 1,000.
- `qbd.priceLevels.list` takes `itemId`, an alias of `itemIds` with Conductor's name for this filter. Both take one item ID; both with different values return `400 INVALID_PARAMETER`.

## 0.10.0 (2026-10-27)

- `invoke_api_endpoint` with the `requests.retrieve` operation returns `recoveredObjectId`: the id of the object a write created or changed when the platform recovered that write after a lost acknowledgement. Such a request shows `succeeded`, `applied` and `recovered: true` with `result` null; read the object by this id. Null for every other request.
- A list you keep reading keeps its QuickBooks session open for up to 10 minutes. The 2-minute session cap ended longer list reads with `410 CURSOR_EXPIRED` (`session_ended`). See the API changelog.

## 0.9.1 (2026-10-21)

- Merge tools describe `QBD_MERGE_NOT_ALLOWED`: QuickBooks refused the merge (status 3500) without naming a cause, nothing changed, and the merge must not be retried automatically. See the API changelog.

## 0.9.0 (2026-10-19)

- Released in lockstep with the other Desktop Accounting API packages; no entries for this package.

## 0.8.0 (2026-10-13)

- `invoke_api_endpoint` checks required query arguments before calling, like path arguments: a delete without `confirm` or a custom field definition delete without `ownerId` returns an error naming the argument and sends nothing. A boolean query argument must be `true`, `false`, `"true"` or `"false"`.
- Tool annotations come from the API contract (`x-daapi-effect`, `x-daapi-idempotent`). `destructiveHint` is true for deletes, voids, merges, passthrough, a company file identity reset and a secret rotation, and no longer for updates, custom field values, cleared status or canceling a queued request. `idempotentHint` is true for reads and for `end_users_disable_connection`, `end_users_enable_connection`, `requests_cancel` and the cleared-status update.
- **Breaking:** custom field definition update and delete take the definition's current name as `definitionName` (it was `name`, next to the body's own `name`).
- A list-record delete reports `deleted: false` with `deactivated` and `isActive` when QuickBooks kept the record; see the API changelog.
- The README covers `confirm` on deletes and merges, the custom field `operation`, public and private owner IDs and the read-back of list deletes.
- **Breaking:** a list-object delete's `deleted` and `deactivated` can be null: QuickBooks accepted the delete but reading the record back failed. The request then succeeds with `outcome` applied and a new `QBD_DELETE_NOT_VERIFIED` warning; do not send the delete again. A failed write the API verified as applied keeps `outcome` applied and is not retryable.
- List-object delete results gain `retainedBecause`: `multi_user_mode` when QuickBooks kept the record because the company file was open in multi-user mode (it deletes in single-user mode).
- New error code `QBD_REQUIRES_SINGLE_USER_MODE` (`409`, not retryable, outcome `not_applied`): merges and custom field definition deletes are refused before sending while the company file is open in multi-user mode, and custom field values QuickBooks refuses there (status 3180 or 3120) map to it. `integrationConnections[].companyFile.fileMode` (`single_user` / `multi_user`) shows the mode of the last session.
- A lead request QuickBooks does not process (status 3231, even a plain lead list) answers `422 QBD_OPERATION_UNSUPPORTED` with alternatives instead of `QBD_REQUEST_ERROR`.
- `qbd.vehicleMileage.delete` reads the trip first: an unknown ID answers `404 QBD_OBJECT_NOT_FOUND`; an existing trip answers `422 QBD_OPERATION_UNSUPPORTED` (QuickBooks refuses the delete with status 3160 even on a fresh company file) without sending the delete.
- The `quickbooks_closed_unexpectedly` diagnosis needs QuickBooks' "Unexpected error" (HRESULT 0x80040402) in a session the Web Connector never closed, and silence since its last contact; its steps first have the end user check that QuickBooks closed and no other application is updating.
- Batches (`qbd.batch`) follow the same rules: a list-delete member reads the record back (`deleted`, `deactivated`, `retainedBecause`, and a `QBD_DELETE_NOT_VERIFIED` member warning when the read-back failed), a batch holding a merge or custom field definition delete is refused with `409 QBD_REQUIRES_SINGLE_USER_MODE` in multi-user mode (`details.index` names the member), a lead member QuickBooks does not process is `QBD_OPERATION_UNSUPPORTED`, a vehicle mileage delete member is refused with `422 QBD_OPERATION_UNSUPPORTED`, and batch delete and merge members require `confirm` like the typed calls.
- **Breaking:** a batch member for custom field definition update or delete takes `pathParams.definitionName` (was `pathParams.name`), as the typed calls do.
- A custom field definition delete reads the owner's definitions back in the same request: `CustomFieldDefinitionDeleted` gains `deleted` (true only when the definition is gone, false when QuickBooks kept it, null when the read-back failed with a `QBD_DELETE_NOT_VERIFIED` warning) and `retainedBecause` (`multi_user_mode` or `unknown`), on the typed call and as a batch member.
- `QBD_REQUIRES_SINGLE_USER_MODE` now needs QuickBooks' own evidence: a custom field value refused with another 3180/3120 message keeps its code (for example not found, or `QBD_TRANSIENT_ERROR` for a record modified by another user); a generic data-extension refusal in multi-user mode keeps its code with `details.possibleCause: multi_user_mode`.
- A batch member QuickBooks refused is `not_applied` in its result and its error, whatever other members did; a lead member under `continueOnError` after another member failed is `QBD_OPERATION_UNSUPPORTED`, not `not_processed`; the vehicle mileage refusal carries `details.index`.
- New error code `QBD_REAUTHORIZATION_REQUIRED`: `503`, not retryable. QuickBooks answered the Web Connector with 0x80040435 and asks its Admin to reauthorize the application in Edit > Preferences > Integrated Applications; nothing was sent. It answered `QBD_CONNECTION_ERROR`. New diagnosis cause `quickbooks_reauthorization_required`.
- A company file QuickBooks cannot reach at its stored location (0x80040408 for a path on a drive letter other than C:, usually a disconnected mapped network drive, or for the same path twice in a row) answers `QBD_COMPANY_FILE_NOT_FOUND` with `details.reason` `path_unreachable`, `details.pathKind` and `details.refusals`, and the new diagnosis cause `company_file_not_found` ranks first. It answered `QBD_WRONG_COMPANY_FILE_OPEN` ("a different company file is open").
- A QuickBooks status 3170 whose message says the record is in use, locked or being edited answers `409 QBD_OBJECT_IN_USE` with the `record_in_use` diagnosis (not retryable for a deletion). It answered `422 QBD_REQUEST_ERROR`. QuickBooks does not lock every open record, so the documentation no longer promises that an open window blocks a change.
- A payment item or job type name that is already in use answers `409 QBD_DUPLICATE_NAME` with `param` `name` (QuickBooks status 3180). It answered `422 QBD_REQUEST_ERROR`.
- `qbd.customFieldDefinitions.list` without filters returns the public definitions (`ownerId` `"0"`); it returned none. `ownerIds` together with `assignToObjects` lists the definitions of those owners assigned to those record types, private ones included; the combination was refused.
- Vehicle mileage `createdAt` and `updatedAt` are date-times: midnight UTC when QuickBooks reports only a date. They were plain dates, which the Java SDK could not parse.
- A single request ends its Web Connector session as soon as QuickBooks answers it, so QuickBooks no longer counts the application as using the company file for 2 seconds afterwards; only a request sent within 30 seconds of another keeps the session open for the next one.

## 0.7.0 (2026-10-12)

- `qbd.batch` runs up to 25 typed QuickBooks Desktop operations in one call through `invoke_api_endpoint`. Its schema stays compact: each member names its `operationId` and carries that operation's `pathParams`, `query` and `body` (`get_api_endpoint_schema` of the member's operation describes them). A read-only connection keeps `qbd.batch` for reads and refuses a batch with a write member before sending it.
- A recovered `qbd.batch` (lost response, every create found in QuickBooks by its `externalId`) gives each create member's QuickBooks ID in `recoveredObjectId`; the agent retrieves the record by that ID instead of resending.
- Change feed subscription tools: `change_feed_subscriptions_create`, `_list`, `_retrieve`, `_update` and `_delete`. A subscription polls the project's connected end users for changed and deleted records and sends `data.changed` webhooks with their IDs.

## 0.6.0 (2026-10-12)

- `webhook_endpoints_rotate_secret` works: the API honors the idempotency key the server sends and answers an unknown endpoint with `404 RESOURCE_MISSING`.
- A `QBD_OBJECT_IN_USE` error that is not retryable (a deletion of an object other records still use) tells the agent not to retry the call and to deactivate the object instead.

### Operations added in this release

Listed after the release (2026-10-12): the entry above named the fixes but not the operations 0.6.0 added. 155 new operations, by operation ID (method names follow each SDK's conventions):

- `qbd.accounts`: `delete`, `merge`, `setCustomField`
- `qbd.billCheckPayments`: `setCustomField`
- `qbd.billCreditCardPayments`: `setCustomField`
- `qbd.billingRates`: `create`, `delete`, `list`, `retrieve`
- `qbd.bills`: `setCustomField`
- `qbd.buildAssemblies`: `setCustomField`
- `qbd.checks`: `setCustomField`
- `qbd.classes`: `delete`, `merge`
- `qbd.creditCardCharges`: `setCustomField`
- `qbd.creditCardCredits`: `setCustomField`
- `qbd.creditCardRefunds`: `setCustomField`
- `qbd.creditMemos`: `setCustomField`
- `qbd.currencies`: `delete`
- `qbd.customFieldDefinitions`: `create`, `delete`, `list`, `update`
- `qbd.customerMessages`: `create`, `delete`, `list`, `retrieve`
- `qbd.customerTypes`: `delete`
- `qbd.customers`: `delete`, `merge`, `setCustomField`
- `qbd.dateDrivenTerms`: `delete`
- `qbd.deposits`: `setCustomField`
- `qbd.discountItems`: `delete`, `merge`, `setCustomField`
- `qbd.employees`: `delete`, `setCustomField`
- `qbd.entities`: `list`, `retrieve`
- `qbd.estimates`: `setCustomField`
- `qbd.fixedAssetItems`: `create`, `delete`, `list`, `retrieve`, `setCustomField`, `update`
- `qbd.inventoryAdjustments`: `setCustomField`
- `qbd.inventoryAssemblyItems`: `canBuild`, `delete`, `setCustomField`
- `qbd.inventoryItems`: `delete`, `merge`, `setCustomField`
- `qbd.inventorySites`: `delete`
- `qbd.inventoryTransfers`: `create`, `delete`, `list`, `retrieve`, `update`
- `qbd.invoices`: `setCustomField`
- `qbd.itemGroups`: `delete`, `merge`, `setCustomField`
- `qbd.itemReceipts`: `setCustomField`
- `qbd.items`: `list`, `retrieve`
- `qbd.jobTypes`: `create`, `delete`, `list`, `retrieve`
- `qbd.journalEntries`: `setCustomField`
- `qbd.leads`: `create`, `list`, `retrieve`, `update`
- `qbd.nonInventoryItems`: `delete`, `merge`, `setCustomField`
- `qbd.otherChargeItems`: `delete`, `merge`, `setCustomField`
- `qbd.otherNames`: `delete`, `setCustomField`
- `qbd.paymentItems`: `create`, `delete`, `list`, `merge`, `retrieve`, `setCustomField`, `update`
- `qbd.paymentMethods`: `delete`
- `qbd.payrollNonWageItems`: `delete`, `list`, `retrieve`
- `qbd.payrollWageItems`: `delete`, `update`
- `qbd.priceLevels`: `delete`
- `qbd.purchaseOrders`: `setCustomField`
- `qbd.receivePayments`: `setCustomField`
- `qbd.salesOrders`: `setCustomField`
- `qbd.salesReceipts`: `setCustomField`
- `qbd.salesRepresentatives`: `delete`
- `qbd.salesTaxCodes`: `delete`
- `qbd.salesTaxGroupItems`: `delete`, `merge`, `setCustomField`
- `qbd.salesTaxItems`: `delete`, `merge`, `setCustomField`
- `qbd.salesTaxPaymentChecks`: `setCustomField`
- `qbd.serviceItems`: `delete`, `merge`, `setCustomField`
- `qbd.shippingMethods`: `delete`
- `qbd.standardTerms`: `delete`
- `qbd.statementCharges`: `create`, `delete`, `list`, `retrieve`, `setCustomField`, `update`, `void`
- `qbd.subtotalItems`: `delete`, `merge`, `setCustomField`
- `qbd.toDos`: `create`, `delete`, `list`, `retrieve`, `update`
- `qbd.transactions`: `updateClearedStatus`
- `qbd.unitOfMeasureSets`: `delete`
- `qbd.vehicleMileage`: `create`, `delete`, `list`, `retrieve`
- `qbd.vehicles`: `create`, `delete`, `list`, `retrieve`, `update`
- `qbd.vendorCredits`: `setCustomField`
- `qbd.vendorTypes`: `create`, `delete`, `list`, `retrieve`
- `qbd.vendors`: `delete`, `merge`, `setCustomField`
- `qbd.workersCompCodes`: `create`, `delete`, `list`, `retrieve`, `update`

## 0.5.4 (2026-10-09)

- Released in lockstep with the other Desktop Accounting API packages; no entries for this package.

## 0.5.3 (2026-10-09)

- Releases publish to npm through trusted publishing (GitHub OIDC) with provenance; no npm token is used. The publish script checks that npm is new enough.

## 0.5.2 (2026-10-09)

- Released in lockstep with the other Desktop Accounting API packages; no entries for this package.

## 0.5.1 (2026-10-09)

- Released in lockstep with the other Desktop Accounting API packages; no entries for this package.

## 0.5.0 (2026-10-09)

- `list_api_endpoints` finds the searches its description suggests: "profit and loss" and "open invoices" now return the report operation and name the matching `reportType` (for example `profit_and_loss_standard`, `open_invoices`). Words match as tokens against the operation name, resource, summary, description, path, parameter names and report types; case, plurals and stop words do not matter, common synonyms count (P&L, A/R, supplier for vendor), and results come best match first. An exact operation or tool name (`qbd.salesOrders.list`, `qbd_sales_orders_list`, `generalSummary`) is found and listed first.

## 0.4.0 (2026-10-08)

- The endpoint catalog follows the API contract: employee responses carry the warning `QBD_PERSONAL_DATA_WITHHELD` for each Social Security number QuickBooks withheld, integration connections report `personalDataAccess`, and a failed passthrough's error `details.requests` lists the status of every qbXML message.

## 0.3.0 (2026-10-08)

- Error results give the error catalog's cause and fixes before the `<untrusted-data>` envelope, so the model follows them; the message and details, which can quote QuickBooks data, stay inside it.
- A write whose outcome is pending and one whose outcome is unknown get different guidance, and both name the request that keeps running (`details.requestId`) instead of the HTTP call's ID. A read timeout gets a next step, a non-JSON error on a write says to resend only with the same idempotency key, and `Retry-After` is passed on.
- The endpoint catalog follows the API contract: `qbd.reports.budgetSummary` requires `fiscalYear`, the inventory valuation summary no longer takes `basis` (QuickBooks rejects it), and the `connection.company_file_remarked` webhook event is listed.

## 0.2.1 (2026-10-07)

- The endpoint catalog follows API contract sha256 `b5774d24bc81` (documentation only): `revisionNumber` and `updatedAt` change at most once per second, the status 3261 personal-data fixes, and what item sites return without Advanced Inventory.

## 0.2.0 (2026-10-07)

- QuickBooks data in tool results, and error details that may quote it, is wrapped in an `<untrusted-data>` envelope with a fixed note telling the model not to follow instructions inside it. `<` is escaped, so the data cannot close the envelope.
- `destructiveHint` marks every write tool except additive ones (creates, and testing or resending a webhook), so clients ask before an update, delete, void, cancel, passthrough, secret rotation or company file reset.
- Without `--read-only`, the server recognizes a read-only secret key, with a check that changes nothing, and hides the write tools.
- `--code-allow-http-gets`, Conductor's read-only flag, is accepted as an alias of `--read-only`, and `handleMcpRequest` treats Conductor's `x-stainless-mcp-client-permissions` header as read-only.
- The endpoint catalog follows the API contract: with `ids` or `refNumbers`, `limit` is ignored (every match comes in one page) instead of rejected.

## 0.1.1 (2026-10-06)

- The README is rewritten: setup for each MCP client, read-only keys, the tools and library use. Its code samples are type-checked against the package before release.

## 0.1.0 (2026-10-06)

First release of `@desktopaccountingapi/quickbooks-desktop-mcp`, generated from API contract sha256 `1cc3058cecb5` (API version 1.0.0, 275 operations).

- Local MCP server over stdio: `npx -y @desktopaccountingapi/quickbooks-desktop-mcp`. Node.js 20 or later on Windows, macOS and Linux; no other runtime and no runtime dependencies.
- Tools: `list_end_users`, `list_api_endpoints`, `get_api_endpoint_schema`, `invoke_api_endpoint`, `search_docs`; optional one tool per operation with `--resources`.
- Writes carry an `Idempotency-Key`; an unknown outcome is reported with recovery steps, never resent.
- `--read-only` hides and refuses writes; read-only secret keys are enforced by the API.
- Library exports (`McpServer`, `handleMcpRequest`, `Tools`) to embed the server in your own process.
