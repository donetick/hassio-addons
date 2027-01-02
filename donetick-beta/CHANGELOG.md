## 0.1.76-beta.3:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## 0.1.92-beta.11:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 9e1231ff9bff3b27a3d423f16c7dc59a77a0c26f: Improve self-hosting setup, config loading, and first boot (@meauxt)
* b9294349d1cea61b7084a46bcc942617793ad4e7: Keep explicit local storage on the working directory (@meauxt)
* f09c5198cdde1e6d92904da1f5dd8dc5cf8abe99: Merge pull request #1107 from donetick/meauxt/improve-selfhosting-getting-started (@meauxt)

## 0.1.92-beta.10:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 3cbf0ae6d212bcf31eb72b8ff7a4eb22641832cd: Add per-occurrence planned reminder time for chores (@meauxt)
* 3ed17c321b8f3a748bc08ad8ce3412096f41e473: Queue concurrent SQLite writers instead of failing them (@meauxt)
* cc772cd5c6d8318ea347e50bcafe74c6b807296f: Merge pull request #1097 from donetick/meauxt/sqlite-immediate-transactions (@meauxt)
* 15a5a495cd2252604169dcf42fb06d255ec5d4ee: Merge remote-tracking branch 'origin/develop' into meauxt/rescheduling-planner (@meauxt)
* bce2afc87fdcd42c23c0ed78b6dad21156180876: Add test for concurrent planned_for updates (@meauxt)
* 756d42ad85d424e7b450c2d935c1bcb7b406e343: Keep plans and reminders consistent when schedules change (@meauxt)
* 81a750c36d385ca6b623c00d6d55ea0470ae925b: Lock the chore before the sync cursor in Thing triggers (@meauxt)
* a95b9942efe85cd9b4a787ae3de92b9c089b64f6: Merge pull request #1098 from donetick/meauxt/rescheduling-planner (@meauxt)

## 0.1.92-beta.9:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 275f2dc75f13025708fc7c7f42d888d79a53f0ac: test(sync): create the sub_tasks table in the handler fixture (@claude)
* c4f2e5fcb46d1083cfcdede265b3766e1a415a63: Merge pull request #1095 from DelayLama/fix/sync-test-subtasks-migration (@meauxt)

## 0.1.92-beta.7:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 23c7d86eaace4b7159ea83dbc102978edd06215d: feat: Serve the frontend under a path prefix (@pboushy)
* a0284f573aabb1cd5c3b7dc259c5fe9908fe3980: Merge pull request #987 from pboushy/feat/ha-ingress (@meauxt)

## 0.1.92-beta.6:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* f59ebb77163a46d10af90897dadcc6da133c0c26: Count profile photos in circle storage usage (@torbenvanassche)
* 53de46791a79141c0f53bba6b81f604d4d08e86f: Treat an unset circle storage quota as unlimited (@torbenvanassche)
* c80fda509ca8796fa05d8f64bbdbb43350261637: Merge pull request #1060 from torbenvanassche/profile-photo-storage-usage (@meauxt)

## 0.1.92-beta.5:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 5c0425c3fc4c41ac14ecb3ab1b6a3135a19a2145: Allow API tokens to manage away periods (@torbenvanassche)
* 4ae4d4e1fd2b4ce4dac3d4035e595b0d1e9334b8: Merge pull request #1084 from torbenvanassche/away-api-token-scopes (@meauxt)

## 0.1.92-beta.3:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 3bd15fe1c0fa6d0dfa3c583f6be52f59b903b7f9: Fix notification when user is Plus (@meauxt)
* 06745adc9c1b18bd03bdf0eab76234c5ddb3d5bd: Merge pull request #1077 from donetick/notification-for-plus-fix (@meauxt)
* 95f78cea47b9ebe0844d3450f2c26080e6b10eb1: Fix rolling day-of-month chores repeating missed dates (@meauxt)
* e46645960b2c704457eefa0a89a71055e35dcddd: Merge pull request #1078 from donetick/meauxt/fix-skip-missed-monthly (@meauxt)

## 0.1.92-beta.2:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 86cbe4a90cae51f3220599bfc9201848ca5cdf51: Update README.md to enhance app availability information and clarify notification options (@meauxt)

## 0.1.92-beta.1:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 1964aa7374dfc3fb1a0de328e6d2707fd2328d15: Add migration to backfill API token scopes for pre-existing tokens (@meauxt)
* d899231e2100030183e5ac2ffa60fd6fab5a36f6: Merge pull request #1038 from donetick/fix-token-scope (@meauxt)

## 0.1.91-beta.1:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 095d434c484af09817f79510bf551b334d0382a9: refactor(chore): resolve the weekday start timezone with choreLocation (@theluckystrike)
* 72175629dea43d71d9bdfe574fcf2869dd28ade6: Update GetChores call to enable fetching additional changes (@meauxt)
* 4f987da81752e08bcf4056fbb89c8b7d1bc0914c: Allow setting reminders in MCP create_chore and update_chore (@meauxt)
* 96138eddfc723c699f28ad7c86b940745a0faf5d: Merge pull request #1030 from donetick/meauxt/mcp-allow-setting-notifications-in-create_chore (@meauxt)
* bb398ca26c02d5de423d76dd2ddb57a682195fa3: Merge pull request #955 from theluckystrike/fix/weekday-start-chore-location (@meauxt)

## 0.1.90-beta.2:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 303a97d67c3d9760bcfed5dae780170d4fc25804: Rework swagger gen documentation to include /api routing (@hoborm)
* e10572b12098abbbce0f0cb7662d1ec9b71bb938: Merge pull request #1025 from hoborm/bugfix/swaggergen-path-fix (@meauxt)

## 0.1.90-beta.1:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* e0d3d8a51228c94eb0236ae6745f9cbaaf6aaa29: Implement API token scopes and enhance token management features (@meauxt)
* f57a4bf4b1074948dbb94c0a34762f229bb3e083: Enhance API token management by adding new scopes and refining token validation logic (@meauxt)
* c23f505b2d82b6c1eaf7d6d34bb77c2785334d79: Add support for custom rotation (@meauxt)
* cc3bf9484a7124509a53aa5200c801f8aa5a178f: Implemented custom assignment rotation backend support. (@meauxt)
* 28304c0c1f621207968158e71a7e2f009fdf56f6: Fix https://github.com/donetick/donetick/issues/703 (@meauxt)
* ba4cf8e987d925638ac66230910fad578f36c72c: Merge pull request #1022 from donetick/meauxt/clicking-undo-on-a-completed-task-fails (@meauxt)
* d0be1277d2b365c004ebd95c018ed9f0191b38be: Merge pull request #1014 from donetick/api-token-scope (@meauxt)
* 3407b0fd47cb3c704131fbf760b1a57fac30c71b: Merge pull request #1021 from donetick/meauxt/custom-rotation (@meauxt)

## 0.1.87-beta.6:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* a5485861cb491f0dc87f771a048d7926c62c19ba: fix(chore): clear the due date when an edit sends nextDueDate: null (@pcbeingused333)
* b5650c714f9bc80365b4f975e7344043e76ae4c3: Merge branch 'develop' into fix/clear-due-date (@pcbeingused333)
* 13a40f3409d92a287a39216824723c32e57ac022: fix(scheduler): compare due date month in the chore timezone for day_of_the_month (@raven-clown)
* a599d5c43e144ffed63f8f46b488e1da96ce8a79: chore: merge develop into clear-due-date fix (@pcbeingused333)
* 692800a78065605f388778e3cb934216cce5f93b: feat(mcp): add a built-in MCP server at /mcp (@Fianko-codes)
* de8d4638c8e9225867ac24355e5cb83f35454386: feat(mcp): build the tools on /api/v1 and add labels, projects and filters (@Fianko-codes)
* 4bbb860efed3002b053f7a23e8bea75917179abc: chore: merge develop into clear-due-date fix (@pcbeingused333)
* 687e38d4e51ed013810175988a783f126be88d9a: Emit webhook events for approved reward redemptions (@torbenvanassche)
* cea23b6fc788b566f6c0989faf135856b58715f1: Add opt-in automatic reward approval (@torbenvanassche)
* 73e8fdf64dcb5a262cec3d8d4996f2fef784c8bb: Allow reward redemption for selected members (@torbenvanassche)
* e4c969268011ff7f71bc58400d2890753d35cc70: Update handler.go (@torbenvanassche)
* 31a746c495e9da32c6ebf333908447b2c8fa67e9: filter subscriptions by product ownership (@meauxt)
* 7df071fb742c76d11fcbd1d1d6033af2e6ce2727: Merge pull request #1001 from donetick/seperate-webhook-events (@meauxt)
* 74acc5f5b3ea11b0a170dbe1c85490ec20dad5d8: Merge pull request #993 from torbenvanassche/reward-approved-webhook (@meauxt)
* b0f08ff4631b2c9ce984ca226dfd4bc4c82677c0: Merge pull request #994 from torbenvanassche/reward-auto-approval (@meauxt)
* ee685536282c986709206ed251ded572c1f96dae: Merge branch 'develop' into feat/mcp-server (@meauxt)
* c18bd514e6727e8c922f86805bf3089e1f183fe1: Merge pull request #983 from Fianko-codes/feat/mcp-server (@meauxt)
* c790444511b64503e550ed9bca870b4045b44f37: Implement notification transport validation and enhance chore recurrence tests (@meauxt)
* faa01e95ac60d91e41c56c0e3db012a6d67b34fc: Merge pull request #1002 from donetick/followup-mcp (@meauxt)
* 47f1bcd752c8f06f9a70c33f86294fc2ac1cb498: Refactor GetChores to always include subtasks and simplify query parameters (@meauxt)
* 2c124f1acdde8a6b965b951729cbb1255b905475: Merge pull request #1003 from donetick/fixes-1122 (@meauxt)
* 437767eb99e2158a20fe30b1eb6452e107b3e059: Merge pull request #949 from raven-clown/fix/day-of-month-utc-month-mismatch (@meauxt)
* 78c43983b9a549e79c19fd88221cb13d6bc95c81: Merge pull request #907 from pcbeingused333/fix/clear-due-date (@meauxt)

## 0.1.87-beta.5:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* b9af278613e6662b5adf86ffe10a188ba8db67c8: Allow API tokens for reward endpoints (@torbenvanassche)
* 83eb59cd865704a3c635aa009b686a000930224f: Merge pull request #992 from torbenvanassche/rewards-api-token-support (@meauxt)

## Unreleased

- Default the attachment size limit to 10 MiB (10485760 bytes).
- Expose optional S3-compatible storage settings while preserving existing backend configuration by default.
- Export the S3 provider as `s3` and expose attachment limits, quota, and public asset settings.
- Document self-hosted S3 services and explicit local filesystem opt-in for development, with a startup warning.
- Fix `disable_signup` so enabling it blocks new account registration.

## 0.1.87-beta.4:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* b4dd370c670cbdff519b5697748d827ffbfc964a: fix: accept numeric Thing trigger values in chore requests (@mvanhorn)
* 26d1d34b133af9e06d6db497bea5f16abb4de147: Merge upstream develop (@mvanhorn)
* 183e309f368c20e83d303de601da2e571f8820a9: Merge remote-tracking branch 'upstream/develop' into fix/889-numeric-thing-trigger-request (@mvanhorn)
* 4178a4bd8f5bb0d1fac16cf9d8ab43cdb20920f6: fix(Calendar): returns VTODO instead of VEVENT ( <>)
* 4af10ac4a21f0d34cbbca31d06ad90a53a65c3d7: fix(Calendar): reverts back to VEVENT and sets status to CONFIRMED ( <>)
* 5bc9b74c2bd5e021bc8c83957b47bf7f5530687e: Merge remote-tracking branch 'upstream/develop' into fix/889-numeric-thing-trigger-request (@mvanhorn)
* e7b91c9cdb3c5a5140a853e2d70ec905f732a5c3: feat: Implement plus-only event handling and downgrade logic for notification preferences (@meauxt)
* a3ffb6c4100807ec6aea87ac5e72c3e293dc10bf: Merge pull request #984 from donetick/notification-improvments (@meauxt)
* da3ee4ef630a79a7b5baf5a079becdac76e08509: Implement webhook client and validation logic (@meauxt)
* aef01e021bd04011510354d8258db8d72724480a: feat: Enhance webhook client to handle stalled responses and improve throttling logic (@meauxt)
* 37b478b822eeb9d8ca4ca5e797c244bcf85512bf: Add schedule bounds functionality and validation for chore recurrence (@meauxt)
* d10b2e2edeae1469be2c3d4e6f4d22ddf545b4be: Merge pull request #986 from donetick/task-window (@meauxt)
* 0c34a15b394786dcf490bc5c3b8532b7ed79d77b: Merge pull request #985 from donetick/webhook-enhacement (@meauxt)
* ae43939dd919c04fd8ba088cdec1a3e38218e6e6: Merge pull request #967 from brock0124/develop (@meauxt)
* e4f5f65a034bce330a58f3036c1b92021b494029: Merge pull request #912 from mvanhorn/fix/889-numeric-thing-trigger-request (@meauxt)

## 0.1.87-beta.3:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 0cd0615f7e80ed65326ca6a7c9371ca450060bab: fix(storage): delete S3 objects at the key they were saved under (@pcbeingused333)
* c9c0eacf503de5b4a1f81567119c5cd7e2faee40: fix(chore): do not panic completing a chore with a window but no due date (@pcbeingused333)
* f6d4acebeb84e3c3792911ac7e509010324762f9: fix: update RevenueCat event structure and improve subscription handling (@meauxt)
* 724b8bdf5f2321cf7c4384c9ea125341f819d995: fix: enhance error logging for user retrieval in RevenueCat webhook handlers (@meauxt)
* 6f8e8266fb34f9f5ecb4c803a30cc43641ba993a: fix: implement GetSubscription method and enhance webhook subscription expiry handling (@meauxt)
* 6f535d17c9f0332345f41b603e6825fdcebc563f: fix: implement TransferRevenueCatSubscriptions and enhance webhook event handling (@meauxt)
* 897e79c036a0adc0f8d83aeb49d3cdacae52ff81: Merge pull request #909 from pcbeingused333/fix/s3-delete-key-separator (@meauxt)
* f703de20465326775f7a8e6dd72d08ca2bcf375f: Merge pull request #973 from donetick/fix-renewal-issue (@meauxt)
* ef8e55502ba6690115bcceff6213868aec4b7271: fix(storage): route public-object deletes to the public bucket (@meauxt)
* b9bea92d686e76b32ba747d415342c913b14d0e0: fix(user): enhance profile photo management and cleanup for S3 URLs (@meauxt)
* 2766e4930a654ad992904adfe70150a19282dd54: Merge pull request #974 from donetick/s3-fix-deletion-public-private (@meauxt)
* 408015cdd58972516074640c04693ab03544c060: Merge pull request #942 from pcbeingused333/fix/completion-window-nil-due-date (@meauxt)
* e518c9a567d50e9d85c3a65725ad6fb20d374311: correct spellign and fix linting (@meauxt)
* 582841abed458ebb4d3579e0355fc1d154fddf28: Merge pull request #975 from donetick/lint-fix-and-spelling (@meauxt)

## 0.1.87-beta.2:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* cc83bc0806e78b035d9e6401b662ccce4c621fcc: fix: Ending space causing docker run command to fail (@Duc-LLR)
* 5f906d8033e5b2281abc4781a8ce858c74ba607e: fix: keep "always" chores active after approval or skip (Claude Opus 5.5 <noreply@anthropic.com>)
* bb57aa30cff369cff872c2907144fb759b1d696a: Merge pull request #962 from hoge6b01/fix/always-chore-approve-skip (@meauxt)
* f94246e0198d1a480214903d436dc256ebb44b44: Merge pull request #957 from Duc-LLR/fix/docker-run-cmd (@meauxt)

## 0.1.87-beta.1:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 489161f33866d0434866d05ce5e2c6c672644b54: implement bulk creation of chores with validation and response handling (@meauxt)
* 12d8159783b1cc937ac50e00d5c4b6273b51dc9a: feat: enhance security for asset and user image handling to prevent path traversal (@meauxt)
* ebfb340d7bd4e2e009d6f2f9ad073868acaf6412: Merge pull request #953 from donetick/1101-fixes (@meauxt)

## 0.1.86-beta.2:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 07d18545dc3e2d12f7f3ec80055d3e74ef563223: feat: add timezone field to sign-up request and validate input (@meauxt)
* e247327abc93a094f120a899f67c82a8a8bd175a: Merge pull request #947 from donetick/1031-fixes (@meauxt)

## 0.1.86-beta.1:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 0bda3b38cf3f75bb152e00f00d9bbec3de3b1f88: feat: add circle ID, privacy flag, and assignment strategy to chore details (@meauxt)
* 9706cbd2e329b2f788074f61446ff67676654040: Merge pull request #944 from donetick/fix-permission-chore-details (@meauxt)

## 0.1.84-beta.6:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* dbfba02777cf37ae49986e4a33c4d55ad0a4684a: feat: add support for assignment and pending approval notifications (@meauxt)
* e44a89040f3fe1c4ea0908594bbeb8180d4ec290: Refactor notification handling to use a dispatcher for pending approval and redemption requests (@meauxt)
* 9a72aaf009792d6d24085ca64bec9aafd9b66e94: feat: enhance chore notification handling and add planning tests (@meauxt)
* fea4cd3a0bb26ff83c7a104b05184c74b52457a0: feat: update notification priority handling and preferences for improved user experience (@meauxt)
* 49319331ba324762a77c63052937e538d8374d9f: Merge pull request #940 from donetick/notificaiton-enhance-approvals (@meauxt)
* 36ba835a57355ff669b1688ca3af169f0a81a84b: Merge pull request #941 from donetick/notificaiton-enhance-approvals-remove-priority (@meauxt)

## 0.1.84-beta.5:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 437a640d6d825bd9dc08b46f19ad946b119e995e: Implement item sharing and privacy features for labels and filters (@meauxt)
* ff6508e3fef16b8a5eef1117f04b50c4f347f7f1: Enhance chore broadcasting to handle private labels per recipient and add tests for label privacy (@meauxt)
* 93eac37a878c72e8403b2c0bbb6f6f0f06fd13fd: Merge pull request #936 from donetick/label-filter-acl (@meauxt)

## 0.1.84-beta.4:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 5dd158ab6905e46e37f63740d66e021e7ab015ba: Add Support for Project Views (@meauxt)
* c96c88fd730ca176690c5f36eb1457e8053397a9: Apply fixes (@meauxt)
* 54e4432b847aa47faf7568eb28e29f7e269b91fa: Merge pull request #924 from donetick/project-board-and-list-view (@meauxt)
* bb3c895e141dd583d63d63de0f40e235e534a195: Add tests for chore creation and append logic in project sections (@meauxt)
* 64651537a808a3c7649da20b68945bd4d55e9d65: Merge pull request #927 from donetick/projecd-board-and-list-view-patch (@meauxt)
* 2a0e1dc23a18b377747ce1ccb30bb91b660d137f: Return success count in SendToDeviceTokens when no failures occur (@meauxt)

## 0.1.84-beta.2:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 3cca362e405dfb238cc21582acb54bff04eb99c6: fix(account): remove password requirement for account deletion (@meauxt)
* b09cbf813c296e3b556d010f95921f525f5d47a9: Merge pull request #913 from donetick/reduce-account-deletion-restriction (@meauxt)
* ee533c414edee91be16429ebf8756ad0a5697e9d: Revert "fix(account): remove password requirement for account deletion" (@meauxt)
* 663e7fdf44a2ac949edb133858fe86efd10aa706: Merge pull request #914 from donetick/revert-913-reduce-account-deletion-restriction (@meauxt)

## 0.1.84-beta.1:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 9b2ea2b94a73e496dff8ad2b7258afced412d978: fix(chore): restore handler changes lost in the reward-store merge (@pcbeingused333)
* 466f2cd97adf75b834174fce41d71f68f422ee00: fix(label): remove chore labels attached by another member (@pcbeingused333)
* 8687826cf9d0c0f0da5e1a2a4b9f370a1c74600d: Merge pull request #897 from pcbeingused333/fix/restore-chore-handler-after-reward-merge (@meauxt)
* 549e44c836de6b54f026624ccce9d6e8df726a30: Merge pull request #898 from pcbeingused333/fix/remove-labels-added-by-other-members (@meauxt)

## 0.1.83-beta.1:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* acb859a047075aa2a398c5a893f8e44088b42238: fix: fetch full tag history in go-release checkout (@meauxt)
* 9d9921d45efe336a1a17a81bb55d1a3af4b046a6: Merge pull request #894 from donetick/fix/go-release-checkout-tags (@meauxt)

## 0.1.81-beta.7:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* f12c0564b500fff5c4e51c9b9cb3cc85cd3bbc60: Refactor chore deletion and subtask update broadcasting to pass entire chore object (Mo Tarbin <mhed.t91@gmail.com>)

## 0.1.81-beta.6:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 2406da730e772b87da809c8aa7f03239304638b7: Merge pull request #849 from donetick/fixes-0920 (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.81-beta.5:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* b27733a75f265a2a4bd76a194b9dadbe646754f0: Merge pull request #868 from theluckystrike/fix/donetick-weekday-start (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.81-beta.4:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 0de14d36cbd4f57ae93cf7df2466e73167c6ec40: Merge pull request #874 from torbenvanassche/develop (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.81-beta.3:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* cb3ac38d112374c2c86dad8db950e093df713552: Merge pull request #872 from donetick/calendar-ics (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.81-beta.1:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* f123b3e93bd89141cb0a21ab1f4e7114a783990c: Merge pull request #583 from omarkohl/jip/auto-generate-selfhosted-yaml/qxqnktqw (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.80-beta.5:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 560c4b86b111c9c58058bd4186301640590d5a1f: Merge pull request #578 from omarkohl/jip/clarify-docker-compose-is-for/yunzmlrw (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.80-beta.4:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* b125c4a888fbf0f95bd4ef4a1e139af3dc27292b: Merge pull request #858 from donetick/fix-hassio-integration (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.80-beta.3:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 656525838e83f21bfd584efd25bd435b1e6cec8a: Merge pull request #830 from wesleymerrick/fix/email-app-host-env-var (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.80-beta.2:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 3875c21ac5f578a76c0619266836b5abe4b08319: Merge pull request #850 from donetick/fixes-0920-just-duedate (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.80-beta.1:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 15bbf141eb2e17b577fa802ed0d12157f97fcf44: Merge pull request #802 from donetick/fix-go-release (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.78-beta.3:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 0fb2a3cd017a6efb6a779f262dfef68357d4d011: fix(migration): handle case where no notification targets are created (Mo Tarbin <mhed.t91@gmail.com>)

## 0.1.78-beta.2:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* be6070d66d72c9a93e83f224ea9b8d4365e0cf01: Merge pull request #791 from vFones/fix/column-in-migrations-not-existing (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.78-beta.1:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 06f06f70b3114bcd03fdd7662fac6740f92c3fcf: Merge pull request #786 from donetick/chore-visibility-lock (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.77-beta.5:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* c34f62b9d4b748141be7d7839b476736b9008960: fix: add timeout to Discord webhook http client (#781) (Bunlong Heng <bheng.code@gmail.com>)

## 0.1.77-beta.4:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 0a5d15359259ee2e19797501ea02a21b2febd302: Fix:  issue where update was consider rescheduled (#776) (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.77-beta.3:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 627fe471acf908653404398e3129ae7b060b327a: Implement bumpChoreSyncVersions to manage sync versions for chore updates (#769) (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.77-beta.2:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 8f339f7b12658e2d8dc7ba18102d4f220267ac70: Make sure removing and changing label bump syncverison (#762) (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.77-beta.1:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 59e89003a7ececead5da402fda22a3eeeb3f54ab: Send reminders to all circle members for chores assigned to "Anyone" (#746) (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.76-beta.23:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 59e89003a7ececead5da402fda22a3eeeb3f54ab: Send reminders to all circle members for chores assigned to "Anyone" (#746) (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.76-beta.22:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* a0c4bd66cf931edfb3cc4259301824c0809be516: gofmt (Mo Tarbin <mhed.t91@gmail.com>)

## 0.1.76-beta.21:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* fbd5b15f2ec3a3a4858c8e04b85a4501c494ebe8: Merge remote-tracking branch 'origin/main' into develop-m (Mo Tarbin <mhed.t91@gmail.com>)

## 0.1.76-beta.20:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 8737077cf2cc470eaafc7450ef4a6f53f30fd86d: Run migration script agains sqlite always (#731) (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.76-beta.19:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* efbe9c86c99d1ef9f249d869596ebdfb83165deb: remove the uniqueness  requirement on api token name (#726) (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.76-beta.18:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 964213ec79cb54b82c795a66a7f8210226d6ee7b: unify docker file and add commit to the go releaser (#724) (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.76-beta.17:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* ff0629c5755e346db27a693d945e355a3b8b9f4b: Bugfix/rework api input validation frontend error (#681) (Mihaly Hobor <hoborm@users.noreply.github.com>)

## 0.1.76-beta.16:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* ff0629c5755e346db27a693d945e355a3b8b9f4b: Bugfix/rework api input validation frontend error (#681) (Mihaly Hobor <hoborm@users.noreply.github.com>)

## 0.1.76-beta.15:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 12afbdcc1d3f7811de26d1e76ee11bf92f7f728f: Bug fixes 06 27 2026 (#712) (Mohamad Tarbin <mhed.t91@gmail.com>)

## 0.1.76-beta.14:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 88f6ebc80683ea55f4cf0ec36e4a038fc4d14191: feat(auth): add disable_password_auth option for SSO-only instances (#438) (#699) (Louis-Michel Couture <louim_1@hotmail.com>)

## 0.1.76-beta.13:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 0d160aa90143e0942cfc100332828d88e993835d: add syncVersion field to Event struct for version handling (Mo Tarbin <mhed.t91@gmail.com>)

## 0.1.76-beta.12:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 0d160aa90143e0942cfc100332828d88e993835d: add syncVersion field to Event struct for version handling (Mo Tarbin <mhed.t91@gmail.com>)

## 0.1.76-beta.9:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* 0ca432c1f7731ef9c4c2f00aad7f2f845ef9c2b3: Merge branch 'develop' of https://github.com/donetick/donetick into develop (Mo Tarbin <mhed.t91@gmail.com>)

## 0.1.76-beta.8:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.


## What's Changed
* add log_raw_url option to log password reset URL in console by @meauxt in https://github.com/donetick/donetick/pull/675
* fix(oidc): honor preferred_username claim on OAuth2 signup by @MaikuMori in https://github.com/donetick/donetick/pull/634
* Graceful Validation with Warnings. to make sure we have a non-breaking by @meauxt in https://github.com/donetick/donetick/pull/674
* fix: include validation details in API error responses by @mvanhorn in https://github.com/donetick/donetick/pull/606
* Offline Support: Add Synchronization and Versioning by @meauxt in https://github.com/donetick/donetick/pull/665

## New Contributors
* @mvanhorn made their first contribution in https://github.com/donetick/donetick/pull/606

**Full Changelog**: https://github.com/donetick/donetick/compare/v0.1.76-beta.6...v0.1.76-beta.8

## 0.1.76-beta.6:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* cfc9e4c5687e48ab22d42f59f6b392847af8323e: Bugfix/rework api input validation (#607) (Mihaly Hobor <hoborm@users.noreply.github.com>)

## 0.1.76-beta.5:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* cfc9e4c5687e48ab22d42f59f6b392847af8323e: Bugfix/rework api input validation (#607) (Mihaly Hobor <hoborm@users.noreply.github.com>)

## 0.1.76-beta.4:
> [!WARNING]
> This release is intended for testing purposes only. Please do not use it with production data, as frequent updates and architectural changes may occur between pre-release versions.

## Changelog
* cfc9e4c5687e48ab22d42f59f6b392847af8323e: Bugfix/rework api input validation (#607) (Mihaly Hobor <hoborm@users.noreply.github.com>)

## Changelog
* fcd3bb270b83b691e0ca4f6f6bf9ec47d50bee99: Merge branch 'develop' of https://github.com/donetick/donetick into develop (Mo Tarbin <mhed.t91@gmail.com>)

<!-- https://developers.home-assistant.io/docs/add-ons/presentation#keeping-a-changelog -->
