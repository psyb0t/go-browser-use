# Changelog

Changes are listed per release. Versions follow [semver](https://semver.org).

## v0.8.0, 2026-12-31

- Breaking: removed `CreateSecureTokenSecureTokensPost`, `CreateSecureTokenSecureTokensPostWithBody` and `GetSecureTokenSecureTokensSecureTokenIdGet` with their `WithResponse` variants, from `Client`, `ClientWithResponses` and both interfaces. Also removed `CreateSecureTokenSecureTokensPostJSONRequestBody`, `CreateSecureTokenSecureTokensPostResponse`, `GetSecureTokenSecureTokensSecureTokenIdGetResponse`, the matching `New...Request` and `Parse...Response` functions, and the 422 detail types.
- Breaking: removed `BrowserSessionView.Secrets`, `BrowserSessionItemView.Secrets`, `SecureTokenView.Secrets` and `CreateBrowserSessionRequest.SecretBindings`. Use `SecureTokens`.
- Breaking: `SecureTokenView.SecureTokens` changed from `*[]SecureToken` to `*[]SecureTokenView_SecureTokens_Item`, a union. Read it with `AsSecureLinkFile` and the other `As...` methods.
- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gained methods, so types that implement them must add `CreateSecureLinkSecureLinksPost`, `CreateSecureLinkSecureLinksPostWithBody`, `GetSecureLinkSecureLinksSecureLinkIdGet`, `GetSecureFileBrowsersBrowserIdSecureFilesFileIdGet`, `UploadBrowserSecureFileBrowsersBrowserIdSecureFilesPostWithBody`, `UploadRunSecureFileRunsRunIdSecureFilesPostWithBody` and the `WithResponse` variants.
- Added secure link methods `CreateSecureLinkSecureLinksPost` and `GetSecureLinkSecureLinksSecureLinkIdGet`, with request builders, `Parse...Response` functions, `CreateSecureLinkSecureLinksPostJSONRequestBody` and the response types.
- Added secure file methods `UploadBrowserSecureFileBrowsersBrowserIdSecureFilesPostWithBody`, `UploadRunSecureFileRunsRunIdSecureFilesPostWithBody` and `GetSecureFileBrowsersBrowserIdSecureFilesFileIdGet`, with their params, response types, request builders and parsers.
- Added the types `SecureFile`, `SecureFileBinding`, `SecureFileBindingCategory`, `SecureLinkFile`, `UploadSource` and `UploadSourceType`, and the constants `SecureFileBindingCategoryFile`, `SecureTokenFieldCategoryFile` and `UploadSourceTypeUpload`.
- Added `FromSecureFileBinding`, `MergeSecureFileBinding` and `AsSecureFileBinding` to `BrowserSecureTokensRequest_SecureTokens_Item` and `RunSecureTokensRequest_SecureTokens_Item`, so you can add an uploaded file as a secret.
- Doc comments for `BrowserSecureTokensRequest` and `BrowserSecureTokensResponse` now say a file has no token and is not in the `SecureTokens` list.

## v0.7.0, 2026-12-30

- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gained methods, so types that implement them must add `AddBrowserSecureTokensBrowsersBrowserIdSecureTokensPost`, `AddBrowserSecureTokensBrowsersBrowserIdSecureTokensPostWithBody` and the `WithResponse` variants.
- Added `AddBrowserSecureTokensBrowsersBrowserIdSecureTokensPost` (`POST /browsers/{browser_id}/secure-tokens`) with `AddBrowserSecureTokensBrowsersBrowserIdSecureTokensPostWithBody` and the `WithResponse` variants on `Client` and `ClientWithResponses`. It adds secrets to an existing browser, which has at most 20 secrets, old and new.
- Added `AddBrowserSecureTokensBrowsersBrowserIdSecureTokensPostResponse`, `AddBrowserSecureTokensBrowsersBrowserIdSecureTokensPostJSONRequestBody`, `NewAddBrowserSecureTokensBrowsersBrowserIdSecureTokensPostRequest`, `NewAddBrowserSecureTokensBrowsersBrowserIdSecureTokensPostRequestWithBody` and `ParseAddBrowserSecureTokensBrowsersBrowserIdSecureTokensPostResponse`.
- Added the types `BrowserSecureTokensRequest`, `BrowserSecureTokensRequest_SecureTokens_Item` and `BrowserSecureTokensResponse`, plus the 422 detail types `AddBrowserSecureTokensBrowsersBrowserIdSecureTokensPost422JSONResponseBodyDetail0`, `AddBrowserSecureTokensBrowsersBrowserIdSecureTokensPost422JSONResponseBodyDetail1` and `AddBrowserSecureTokensBrowsersBrowserIdSecureTokensPost422JSONResponseBody_Detail`.

## v0.6.0, 2026-12-29

- Breaking: `CreateBrowserSessionRequest.SecureTokens` changed from `*[]openapi_types.UUID` to `*[]CreateBrowserSessionRequest_SecureTokens_Item`, and `RunCreateRequest.SecureTokens` changed to `*[]RunCreateRequest_SecureTokens_Item`. Each item is a union. Use `FromSecureLinkBinding` or `FromSecureTokenBinding` to set it and `AsSecureLinkBinding` or `AsSecureTokenBinding` to read it. A plain secure link ID string still works but is deprecated.
- Breaking: removed `SecretBinding.Category`, `SecretBinding.SwapRules`, `SecretBinding.Ttl`, `SecretBindingCategory` and its constants `SecretBindingCategoryEmail`, `SecretBindingCategoryToken` and `SecretBindingCategoryUsername`. `SecretBinding.AllowedDomains` changed from `*[]string` to `[]string`.
- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gained methods, so types that implement them must add `AddRunSecureTokensRunsRunIdSecureTokensPost`, `AddRunSecureTokensRunsRunIdSecureTokensPostWithBody` and the `WithResponse` variants.
- Added `AddRunSecureTokensRunsRunIdSecureTokensPost` (`POST /runs/{run_id}/secure-tokens`) with `AddRunSecureTokensRunsRunIdSecureTokensPostWithBody`, the `WithResponse` variants, `AddRunSecureTokensRunsRunIdSecureTokensPostResponse`, `AddRunSecureTokensRunsRunIdSecureTokensPostJSONRequestBody`, `NewAddRunSecureTokensRunsRunIdSecureTokensPostRequest`, `NewAddRunSecureTokensRunsRunIdSecureTokensPostRequestWithBody` and `ParseAddRunSecureTokensRunsRunIdSecureTokensPostResponse`.
- Added the types `RunSecureTokensRequest`, `RunSecureTokensRequest_SecureTokens_Item`, `RunSecureTokensResponse`, `SecureLinkBinding`, `SecureLinkSource`, `SecureLinkSourceType` and the constant `SecureLinkSourceTypeSecureLink`.
- Added `SecureTokens` to `BrowserSessionView`, `BrowserSessionItemView`, `RunCreateResponse` and `SecureTokenView`.
- Deprecated `Secrets` on `BrowserSessionView` and `BrowserSessionItemView`, and `CreateBrowserSessionRequest.SecretBindings`. Use `SecureTokens`, which has the same content.
- Secure Tokens docs now say a browser has at most 20 secrets, and a Zero Data Retention project can use only inline values.

## v0.5.1, 2026-12-28

- Documentation only for the client. Doc comments changed for `SecretBinding.Category`, `SecretBinding.SwapRules`, `SecretBinding.Ttl`, `SecretBindingCategory`, `SecureTokenBinding`, `CreateBrowserSessionRequest.SecretBindings`, `CreateBrowserSessionRequest.SecureTokens`, `RunCreateRequest.SecureTokens`, `BrowserSessionView.Secrets` and `BrowserSessionItemView.Secrets`.
- Secure Tokens are now described as a public beta instead of a private beta. The comments say they are not available on the EU deployment or for Zero Data Retention projects, and no longer say Browser Use turns them on per project.
- `CreateBrowserSessionRequest.SecretBindings` now says the EU deployment ignores the field, so its answer has no `secrets`.
- The comments for `CreateSecureTokenSecureTokensPost`, `GetSecureTokenSecureTokensSecureTokenIdGet` and their `WithBody` and `WithResponse` variants, on `Client`, `ClientWithResponses` and both interfaces, now say the EU deployment answers `404`. The create comments also say a Zero Data Retention project gets `403`.
- No exported API changes.

## v0.5.0, 2026-12-27

- Breaking: `CreateBrowserSessionBrowsersPost`, `CreateBrowserSessionBrowsersPostWithBody`, `CreateBrowserSessionBrowsersPostWithResponse` and `CreateBrowserSessionBrowsersPostWithBodyWithResponse` now take a `*CreateBrowserSessionBrowsersPostParams` argument after the context. `NewCreateBrowserSessionBrowsersPostRequest` and `NewCreateBrowserSessionBrowsersPostRequestWithBody` take it after the server. The new type has an optional `IdempotencyKey` field sent as the `Idempotency-Key` header. Pass `nil` to keep the old behavior.
- Breaking: `CreateSessionShareSessionsSessionIdSharePost`, its `WithResponse` variant and `NewCreateSessionShareSessionsSessionIdSharePostRequest` now take a `CreateSessionShareSessionsSessionIdSharePostJSONRequestBody` argument. Its `TtlSeconds` field sets the life of the share link. Added `CreateSessionShareSessionsSessionIdSharePostWithBody`, its `WithBodyWithResponse` variant and `NewCreateSessionShareSessionsSessionIdSharePostRequestWithBody`.
- Breaking: `SessionShareInfo.ShareToken` and `SessionShareInfo.ShareUrl` changed from `string` to `*string`. Added `SessionShareInfo.ExpiresAt`.
- Breaking: removed the constant `RunCreateRequestModelMinimaxM3` and its `Valid` case.
- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gained methods, so types that implement them must add `ListWorkspacesWorkspacesGet`, `PurgeBrowserSession`, `CreateSessionShareSessionsSessionIdSharePostWithBody` and the `WithResponse` variants.
- Added `ListWorkspacesWorkspacesGet` (`GET /workspaces`) with `ListWorkspacesWorkspacesGetParams` (`PageSize`, `PageNumber`), `ListWorkspacesWorkspacesGetResponse`, `NewListWorkspacesWorkspacesGetRequest` and `ParseListWorkspacesWorkspacesGetResponse`.
- Added `PurgeBrowserSession` (`POST /browsers/{session_id}/purge`) with `PurgeBrowserSessionResponse`, `PurgeBrowserSessionResponse202Headers`, `NewPurgeBrowserSessionRequest` and `ParsePurgeBrowserSessionResponse`. The doc comment says it is only for Zero Data Retention projects, and others get 403.
- Added `Metadata` to `RunCreateRequest`, `RunCreateResponse`, `RunSummary` and `ListRunsRunsGetParams`, where it filters runs by tag.
- Added `DurationSeconds` to `RunSummary` and `SessionInfo`, `StepCount` to `RunSummary`, and `SolveCaptchas` to `RunBrowserSettings`, `BrowserSessionView` and `BrowserSessionItemView`.
- Added `CdpBaseUrl` and `ProfileId` to `BrowserSessionView` and `BrowserSessionItemView`.

## v0.4.3, 2026-12-26

- Documentation only for the client. Doc comments changed for `SecureTokenBinding`, `SecureTokenField.AllowedDomains`, `SecureTokenBinding.AllowedDomains`, `SecureTokenView.Status`, `SecureTokenViewStatus` and `SwapRule.Host`.
- `SecureTokenBinding` now says a binding value has at most 4096 bytes in its JSON form, in addition to the 4000 byte limit on the value.
- `SecureTokenBinding.AllowedDomains` and `SecureTokenField.AllowedDomains` now say the API changes upper case and Unicode hostnames to lower-case punycode. `SwapRule.Host` now says an international name uses punycode form.
- `SecureTokenView.Status` and `SecureTokenViewStatus` now say `expired` means the link reached `expiresAt` before a submit, or before a run or a browser used the values, and that a submit does not extend this time.
- No exported API changes.

## v0.4.2, 2026-12-22

- Documentation only for the client. Doc comments changed for `CreateBrowserSessionRequest.SecretBindings`, `CreateBrowserSessionRequest.SecureTokens`, `CustomProxy.CaBundle`, `RunCreateRequest.SecureTokens` and `SecureTokenCreateRequest.BrowserId`.
- `SecretBindings` and `SecureTokens` on `CreateBrowserSessionRequest` no longer say they are unavailable with `customProxy`. `RunCreateRequest.SecureTokens` now says it is unavailable only with `externalBrowser`.
- `CustomProxy.CaBundle` now warns that a proxy that decrypts TLS with these certificates can read every value that passes through it, including real secret values and values typed into a secure link.
- `SecureTokenCreateRequest.BrowserId` no longer requires the standalone browser to use the Browser Use proxy.
- No exported API changes.

## v0.4.1, 2026-12-11

- Raised the minimum Go version in `go.mod` from 1.26.11 to 1.26.12, which fixes three Go standard library vulnerabilities found by govulncheck, including GO-2026-7049 in `net/http`.
- The development image uses `golang:1.26.12-trixie`, and the setup guide for the agent skill lists Go 1.26.12.
- The generated client has no API changes.

## v0.4.0, 2026-12-10

- Added Secure Tokens support. New methods `CreateSecureTokenSecureTokensPost`, `CreateSecureTokenSecureTokensPostWithBody` and `GetSecureTokenSecureTokensSecureTokenIdGet` on `Client` and `ClientWithResponses` (the latter with the `WithResponse` variants), with matching request builders and `Parse...Response` functions and entries in both client interfaces.
- Added the types `SecureToken`, `SecureTokenBinding`, `SecureTokenCreateRequest`, `SecureTokenCreateResponse`, `SecureTokenField`, `SecureTokenView` and `SwapRule`, plus the enums `SecretBindingCategory`, `SecureTokenBindingCategory`, `SecureTokenFieldCategory`, `SecureTokenCreateResponseStatus` and `SecureTokenViewStatus` with their constants and `Valid` methods.
- Added `SecretBindings` and `SecureTokens` to `CreateBrowserSessionRequest`, `SecureTokens` to `RunCreateRequest`, and `Secrets` to `BrowserSessionView` and `BrowserSessionItemView`. The spec marks this as a private beta.
- Added `Category`, `SwapRules` and `Ttl` to `SecretBinding`.
- Breaking: `SecretBinding.AllowedDomains` changed from `[]string` to `*[]string`, because the spec no longer requires it for a binding with `category` and `swapRules`. Callers that set or read it must adapt.
- Spec patch: `scripts/patch-spec.sh` now converts `type` arrays that include `"null"` into a nullable field, so the new `secureTokens` fields generate.

## v0.3.3, 2026-12-09

- `ParseDeleteBrowserProfileProfilesProfileIdDeleteResponse` no longer has an explicit case for a 409 status, which v0.3.2 added. The case set no body field, so the parsed response is the same for callers.

## v0.3.2, 2026-12-07

- Documentation only for the client. Doc comments changed for `ListBrowserSessionsBrowsersGet`, `CreateBrowserSessionBrowsersPost`, `UpdateBrowserSessionBrowsersSessionIdPatch`, `GetBrowserSessionProxyBrowsersSessionIdProxyGet`, `UpdateBrowserSessionProxyBrowsersSessionIdProxyPatch`, `ListRunsRunsGet`, `CreateRunRunsPost`, `GetRunRunsRunIdGet` and `GetWorkspaceWorkspacesWorkspaceIdGet`, on `Client`, `ClientWithResponses` and both interfaces.
- The browser session comments now say a session runs until stopped with `{"action": "stop"}` or until its `timeout` ends (default 60 minutes, up to 240), and that closing the CDP connection does not stop it. The list comment documents `pageSize`, `filterBy`, `metadata` and `agentSessionId`, and uses `recordingUrl`. Internal notes about the list endpoint are removed.
- `ParseDeleteBrowserProfileProfilesProfileIdDeleteResponse` now has an explicit case for a 409 status. It sets no body field, so callers see no change.

## v0.3.1, 2026-11-28

- Added the `PaymentRequiredReason` type with the constants `PaymentRequiredReasonApiKeyMonthlySpendLimitReached`, `PaymentRequiredReasonCostLimitReached`, `PaymentRequiredReasonInsufficientCredits`, `PaymentRequiredReasonPaymentFailed`, `PaymentRequiredReasonProfileLimitReached` and `PaymentRequiredReasonWalletInsufficientBalance`. `Valid` accepts them.
- Added the `Reason` field (type `PaymentRequiredReason`) to `APIKeySpendLimitError` and `InsufficientCreditsError`, so callers can tell why a 402 response was returned.
- Documentation: the comment for `InsufficientCreditsError` now describes the profile limit error.

## v0.3.0, 2026-11-27

- Breaking: `OnePasswordSecretSource.IntegrationId` changed from `openapi_types.UUID` to `*openapi_types.UUID` and is now optional (`json:"integrationId,omitempty"`). The API accepts a missing value when the project has exactly one active 1Password integration. Callers that assign or read the field must use a pointer.
- Added the `RunCreateRequestModel` constants `RunCreateRequestModelGpt62Astra` (`gpt-6.2-astra`) and `RunCreateRequestModelGpt62Sol` (`gpt-6.2-sol`). `Valid` accepts them.
- Added the `RunJudgeSettingsModel` constants `RunJudgeSettingsModelGpt62Astra` (`gpt-6.2-astra`) and `RunJudgeSettingsModelGpt62Sol` (`gpt-6.2-sol`). `Valid` accepts them.

## v0.2.3, 2026-11-16

- Added the `RunCreateRequestModel` constants `RunCreateRequestModelBu40` (`bu-4.0`), `RunCreateRequestModelBu40Mini` (`bu-4.0-mini`) and `RunCreateRequestModelBu40Pro` (`bu-4.0-pro`). `Valid` accepts them.
- Documentation: the comments for `RunCreateRequest.Model` and `RunCreateRequestModel` now say that when `model` is omitted, US projects created on or after 16 November 2026 default to BU 4.0, and older US projects keep their previous default.

## v0.2.2, 2026-11-15

- Added the optional judge model settings `RunJudgeSettings.Model` (type `RunJudgeSettingsModel`) and `RunJudgeSettings.ModelParams`, a `*map[string]interface{}` of provider request parameters for the judge.
- Added the `RunJudgeSettingsModel` constants `RunJudgeSettingsModelGemini31Pro`, `RunJudgeSettingsModelGemini35Flash`, `RunJudgeSettingsModelGemini36Flash`, `RunJudgeSettingsModelGemini3Flash`, `RunJudgeSettingsModelGpt55`, `RunJudgeSettingsModelGpt56`, `RunJudgeSettingsModelGpt56Luna`, `RunJudgeSettingsModelGpt56Sol`, `RunJudgeSettingsModelGpt56Terra`, `RunJudgeSettingsModelGpt61Sol`, `RunJudgeSettingsModelGpt61Terra`, `RunJudgeSettingsModelGpt6Astra`, `RunJudgeSettingsModelGpt6Luna` and `RunJudgeSettingsModelGpt6Sol`, and a `Valid` method on the type.
- Documentation: the comments for `RunCreateRequest.Judge` and `RunJudgeSettings` now say judge model choice is being rolled out, that non-null `model` or `modelParams` return 422 until enabled for a project, and that the judge call is billed at the judge model's token prices.

## v0.2.1, 2026-11-13

- Documentation only for the client. The doc comments for `CreateBrowserSessionRequest.Timeout`, `CreateBrowserSessionBrowsersPost` and `CreateBrowserSessionBrowsersPostWithBody` (on `Client`, `ClientWithResponses` and both interfaces) now say browser sessions are charged per browser-hour at your account rate, instead of a fixed $0.02/hour.
- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11, which fixes the `net/http` vulnerability GO-2026-6859 found by govulncheck.
- The development image uses `golang:1.26.11-trixie`, and the setup guide for the agent skill lists Go 1.26.11.

## v0.2.0, 2026-11-07

- Breaking: removed the agent card wallet endpoint `ListAgentcardWalletsAgentcardWalletsGet`, its `WithResponse` variant, `NewListAgentcardWalletsAgentcardWalletsGetRequest`, `ParseListAgentcardWalletsAgentcardWalletsGetResponse`, `ListAgentcardWalletsAgentcardWalletsGetResponse` and the types `AgentCardWalletListResponse` and `AgentCardWalletSummary`. The upstream spec no longer has them. Types that implement `ClientInterface` or `ClientWithResponsesInterface` must drop the methods and add the new ones below.
- Breaking: removed `RunCreateRequest.AgentcardWalletId`, `RunCreateRequest.AgenticAutofillGrantId` and the model constant `RunCreateRequestModelDeepseekV4FlashVision`. Added `RunCreateRequestModelGpt61Terra`.
- Breaking: `QueueMessageRequest.Text` changed from `string` to `*string`. `QueueMessageRequest` is now a union with `AsQueueMessageRequest0`, `AsQueueMessageRequest1`, `FromQueueMessageRequest0`, `FromQueueMessageRequest1`, `MergeQueueMessageRequest0`, `MergeQueueMessageRequest1`, `MarshalJSON` and `UnmarshalJSON`, and a new `ConfirmInputId` field. The struct is no longer comparable.
- Breaking: the 422 response of `CreateRunRunsPostResponse` now uses `RunCreateValidationError` instead of `HTTPValidationError` in `JSON422` and `GetJSON422`. Its `Detail` is a union read with `AsRunCreateValidationErrorDetail0` or `AsRunCreateValidationErrorDetail1`.
- Added network policy endpoints: `ListNetworkPoliciesNetworkPoliciesGet`, `CreateNetworkPolicyNetworkPoliciesPost`, `GetNetworkPolicyNetworkPoliciesPolicyIdGet`, `UpdateNetworkPolicyNetworkPoliciesPolicyIdPatch` and `DeleteNetworkPolicyNetworkPoliciesPolicyIdDelete`, with `WithResponse` variants, request builders and response parsers. Create and update also have `WithBody` variants.
- Added the network policy types `NetworkPolicyCreateRequest`, `NetworkPolicyUpdateRequest`, `NetworkPolicyView`, `NetworkPolicyListResponse`, `NetworkPolicyDomainList`, `NetworkPolicyNotFoundError` and `ListNetworkPoliciesNetworkPoliciesGetParams`, with `DefaultAction` enums (`allow`, `block`). `CreateBrowserSessionRequest.NetworkPolicyId` and `RunBrowserSettings.NetworkPolicyId` attach a policy.
- Added session endpoints `CompactSessionSessionsSessionIdCompactPost` (returns `SessionCompactResponse`) and `GetSessionCostCapSessionsSessionIdCostCapGet` (returns `SessionBudgetResponse`), with `WithResponse` variants, request builders and parsers.
- `QueuedMessage` has new fields `NeedsConfirmation` and `Reason`, and new modes `QueuedMessageModeConfirmed` and `QueuedMessageModeSteer`.
- The 422 assertion in `client_test.go` now reads `Detail` through `AsRunCreateValidationErrorDetail1`.

## v0.1.5, 2026-11-01

- Added browser session proxy endpoints: `GetBrowserSessionProxyBrowsersSessionIdProxyGet` reads a session's proxy, and `UpdateBrowserSessionProxyBrowsersSessionIdProxyPatch` changes it. Both have `WithResponse` variants on `ClientWithResponses`, plus `UpdateBrowserSessionProxyBrowsersSessionIdProxyPatchWithBody` for a raw body.
- Added the request builders `NewGetBrowserSessionProxyBrowsersSessionIdProxyGetRequest`, `NewUpdateBrowserSessionProxyBrowsersSessionIdProxyPatchRequest` and `NewUpdateBrowserSessionProxyBrowsersSessionIdProxyPatchRequestWithBody`, and the response parsers `ParseGetBrowserSessionProxyBrowsersSessionIdProxyGetResponse` and `ParseUpdateBrowserSessionProxyBrowsersSessionIdProxyPatchResponse`.
- Added the types `BrowserProxyUpdateRequest` (`Country`, `CustomProxy`, `Mode`, `Rotate`, `Target`) and `BrowserProxyView` (`Country`, `ExitIp`, `Mode`), with the mode enums `BrowserProxyUpdateRequestMode` and `BrowserProxyViewMode` (`custom`, `direct`, `managed`).
- `CustomProxy` has new optional fields `Protocol` (`CustomProxyProtocol`, `http` or `https`), `CaBundle` and `CaBundleUrl` for proxies that need TLS or a custom CA.
- The six new methods are also added to `ClientInterface` and `ClientWithResponsesInterface`. Code that implements these interfaces, such as a hand-written mock, must add them. Callers of `Client` and `ClientWithResponses` need no change.
- The doc comment for `RunCreateRequest.Model` no longer calls `bu-ultrafast` and `bu-fast` early-access presets.

## v0.1.4, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.3, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.2, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.1, 2026-10-17

- Generated doc comments keep the API's own description text. The spec patch no longer rewrites dashes or wording in descriptions.
- `make sec` uses Semgrep 1.181.0. Its pinned requirements now hash every published file, so the development image also builds on arm64.

## v0.1.0, 2026-10-17

- Added `browseruse`, a REST client generated with oapi-codegen from Browser Use Public API v4, spec version 4.0.0, OpenAPI 3.1.0. It covers all 50 operations across runs, sessions, workspaces, files, wallets, integrations, extensions, browsers, and profiles.
- `make generate` downloads `https://docs.browser-use.com/cloud/openapi/v4.json`, converts nullable unions, constants, and exclusive numeric bounds to OpenAPI 3.0.3 forms, normalizes description prose, and regenerates the client. The spec is not committed.
- Unformatted number fields use `float64`; decimal cost strings stay strings. Added HTTP contract tests, the usage example, and agent integrations.
