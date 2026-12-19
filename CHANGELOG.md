# Changelog

## [2.0.0](https://github.com/KyberDot/infinidysk-bk/compare/v2.3.0...v2.0.0) (2026-12-19)


### ⚠ BREAKING CHANGES

* **api:** startup now fails on unknown INFINIDYSK__ names, out-of-range env values and env list entries without an id. Add a UUID "id" to every entry of INFINIDYSK__PROVIDERS and INFINIDYSK__ARR_INSTANCES.
* **health:** health.check_percent no longer controls imports. health.import_check_percent defaults to 5; set it to your previous percentage to retain the same import depth, or to 100 to retain full import checks and the first-check handoff.
* **api:** infinidysk no longer starts while a Readarr Arr instance is configured. Before upgrading, remove Readarr instances or change them to Chaptarr in Settings > Arr instances. If already upgraded, start the previous version to do so, or override the list with INFINIDYSK__ARR_INSTANCES.

### Features

* **api:** better Lidarr support: more audio formats, faster cleanup after album deletes, and a tagging warning ([#1838](https://github.com/KyberDot/infinidysk-bk/issues/1838)) ([e138a06](https://github.com/KyberDot/infinidysk-bk/commit/e138a062aa1df9f9a85a0aaecf532a2e060fbc98))
* **api:** expose memory breakdown in Prometheus metrics and support packs ([#2164](https://github.com/KyberDot/infinidysk-bk/issues/2164)) ([9812d44](https://github.com/KyberDot/infinidysk-bk/commit/9812d44679539939c3595f2936f58b36498da610))
* **api:** find the admin API reference from Settings, with an optional API browser ([#2089](https://github.com/KyberDot/infinidysk-bk/issues/2089)) ([c5f02f7](https://github.com/KyberDot/infinidysk-bk/commit/c5f02f75ff498819f275c738c327f134386cb437))
* **api:** inspect what an NZB contains without importing it ([#1904](https://github.com/KyberDot/infinidysk-bk/issues/1904)) ([5a88f28](https://github.com/KyberDot/infinidysk-bk/commit/5a88f28ac26fbee8659e20fd3af1e8fbcf21db2d))
* **api:** report memory.stat kinds, swap, /proc/self/status and raw segment-cache size in live resources ([#1902](https://github.com/KyberDot/infinidysk-bk/issues/1902)) ([d300178](https://github.com/KyberDot/infinidysk-bk/commit/d3001788c30b7b37c088c63a58fde21d6b88a73e))
* **api:** rewrite provider speed tests with playback priority and byte budgets ([#2268](https://github.com/KyberDot/infinidysk-bk/issues/2268)) ([dfa41ad](https://github.com/KyberDot/infinidysk-bk/commit/dfa41add0dc19d81e271d56310fc4f76db481a21))
* **api:** send notifications for imports, file health and provider outages ([#2242](https://github.com/KyberDot/infinidysk-bk/issues/2242)) ([11f9c82](https://github.com/KyberDot/infinidysk-bk/commit/11f9c82ee335a3ff437c872e654572343b3db9b6))
* **api:** support Chaptarr instead of the abandoned Readarr ([#1827](https://github.com/KyberDot/infinidysk-bk/issues/1827)) ([24e55b5](https://github.com/KyberDot/infinidysk-bk/commit/24e55b51b6843a7df13364c2a310d77cf36a999c))
* **api:** support full headless deployment ([#1970](https://github.com/KyberDot/infinidysk-bk/issues/1970)) ([12f1dc2](https://github.com/KyberDot/infinidysk-bk/commit/12f1dc2aaa095f88e289d61092dd5f4bf0a3eacf))
* **api:** support pack filename shows the InfiniDysk version that generated it ([#1609](https://github.com/KyberDot/infinidysk-bk/issues/1609)) ([0f1e775](https://github.com/KyberDot/infinidysk-bk/commit/0f1e775bbffacdc3f0f805edbc67600fb13fccbf))
* **api:** the admin API tells how each install gets a newer version ([#2085](https://github.com/KyberDot/infinidysk-bk/issues/2085)) ([91a3996](https://github.com/KyberDot/infinidysk-bk/commit/91a399695ae89f7ed20d572235f754be842ab657))
* **arr:** support Sonarr v5 ([#1833](https://github.com/KyberDot/infinidysk-bk/issues/1833)) ([b743f54](https://github.com/KyberDot/infinidysk-bk/commit/b743f544313a0ad447687c8bcd7a678abab56a63))
* **auth:** show your identity provider's name on the SSO sign-in button ([#1835](https://github.com/KyberDot/infinidysk-bk/issues/1835)) ([1845fe8](https://github.com/KyberDot/infinidysk-bk/commit/1845fe8182b8f084da671ca399a12bff028500d0))
* **auth:** sign in with single sign-on (OIDC), carried over from 1.x ([#1812](https://github.com/KyberDot/infinidysk-bk/issues/1812)) ([4fc3b6a](https://github.com/KyberDot/infinidysk-bk/commit/4fc3b6a4e834c478313466e1af95aa9bbf0b7350))
* **db:** back up your database nightly and restore it from the Maintenance page ([#1809](https://github.com/KyberDot/infinidysk-bk/issues/1809)) ([0c40be7](https://github.com/KyberDot/infinidysk-bk/commit/0c40be7d06360f75e2bca544b940744212ea6357))
* **db:** choose where infinidysk keeps its database and files ([#1858](https://github.com/KyberDot/infinidysk-bk/issues/1858)) ([c1f6f93](https://github.com/KyberDot/infinidysk-bk/commit/c1f6f936462bd2e2a003971ff67c88dd28e331fe))
* **db:** let admins delete the saved SQLite copy after switching to PostgreSQL ([#2233](https://github.com/KyberDot/infinidysk-bk/issues/2233)) ([e95433a](https://github.com/KyberDot/infinidysk-bk/commit/e95433adf08b154702c78e8bcea4aa5f3b5dc556))
* **db:** move from SQLite to PostgreSQL from the settings page ([#1807](https://github.com/KyberDot/infinidysk-bk/issues/1807)) ([20a87fb](https://github.com/KyberDot/infinidysk-bk/commit/20a87fbbb770026a549acd335c350ce01cb353c6))
* **docker:** let the Helm chart rename its resources and annotate the pod ([#1984](https://github.com/KyberDot/infinidysk-bk/issues/1984)) ([6903fbc](https://github.com/KyberDot/infinidysk-bk/commit/6903fbcdac186c36b99e2b61e95cceadbb99532b))
* **health:** keep PAR2 repairs and recovery data in private S3-compatible storage ([#2263](https://github.com/KyberDot/infinidysk-bk/issues/2263)) ([d1f4cf3](https://github.com/KyberDot/infinidysk-bk/commit/d1f4cf3d7ba4fe446c4d34b2991ae851af387dc0))
* **health:** repair damaged files with PAR2 and show progress ([#1932](https://github.com/KyberDot/infinidysk-bk/issues/1932)) ([f295533](https://github.com/KyberDot/infinidysk-bk/commit/f295533fb7a5913710825e8327226ec4f4d1e9cc))
* **health:** separate the import sample from the health sample ([#1901](https://github.com/KyberDot/infinidysk-bk/issues/1901)) ([27b3a20](https://github.com/KyberDot/infinidysk-bk/commit/27b3a206616b54dafea487b9739170ba5ae8522a)), closes [#1864](https://github.com/KyberDot/infinidysk-bk/issues/1864)
* **health:** show why repair cleanup paused and how to resolve it ([#2235](https://github.com/KyberDot/infinidysk-bk/issues/2235)) ([da0f72a](https://github.com/KyberDot/infinidysk-bk/commit/da0f72a04f21cba543649acd398ec9be3f0f36b9))
* **health:** stop a running health check or repair from the Health page ([#1753](https://github.com/KyberDot/infinidysk-bk/issues/1753)) ([02e9b21](https://github.com/KyberDot/infinidysk-bk/commit/02e9b21e320e722f83224d632853a27c2a44adf3))
* **health:** stop repeated automatic replacements of the same episode or movie, and show whether a replacement passed its health check ([#2019](https://github.com/KyberDot/infinidysk-bk/issues/2019)) ([28f4954](https://github.com/KyberDot/infinidysk-bk/commit/28f4954798769cea31e3ee2e1fecb12fbbdec186))
* **import:** import AES-encrypted, nested, and PostgreSQL altmount installs ([#2187](https://github.com/KyberDot/infinidysk-bk/issues/2187)) ([5a8f942](https://github.com/KyberDot/infinidysk-bk/commit/5a8f942cd9ae3ff8527bf01039aa880786dbb451))
* **import:** import altmount libraries, history, and settings into a fresh config ([#2159](https://github.com/KyberDot/infinidysk-bk/issues/2159)) ([b280faf](https://github.com/KyberDot/infinidysk-bk/commit/b280faf68ea49b74a497c8cc2aee6d565eecad94))
* **import:** keep existing altmount symlinks and STRM links playing after migration ([#2171](https://github.com/KyberDot/infinidysk-bk/issues/2171)) ([9c70554](https://github.com/KyberDot/infinidysk-bk/commit/9c705546c7138908569e470d2cc403b45d126382))
* **import:** keep signed Decypharr STRM links playing during migration ([#2222](https://github.com/KyberDot/infinidysk-bk/issues/2222)) ([311e614](https://github.com/KyberDot/infinidysk-bk/commit/311e614db0b408f7a6bb296d5395cabc7d82db09))
* **import:** migrate Decypharr Usenet libraries and symlinks ([#2213](https://github.com/KyberDot/infinidysk-bk/issues/2213)) ([b08a197](https://github.com/KyberDot/infinidysk-bk/commit/b08a1979d498fdd770d72ec223e673a9e2e6d6b5))
* **import:** preview what an altmount install would carry over with import-report ([#2145](https://github.com/KyberDot/infinidysk-bk/issues/2145)) ([53db81e](https://github.com/KyberDot/infinidysk-bk/commit/53db81e386abc57ae8ae35d1b60a6bb39ae59c92))
* **import:** report what a Decypharr library can migrate to infinidysk ([#2203](https://github.com/KyberDot/infinidysk-bk/issues/2203)) ([d2dcbc0](https://github.com/KyberDot/infinidysk-bk/commit/d2dcbc0ad1dc1622ccd79e19618625663e733306))
* **import:** rewrite migrated altmount links in place, retire compatibility automatically, and warn on old Arr webhooks ([#2186](https://github.com/KyberDot/infinidysk-bk/issues/2186)) ([f1e0572](https://github.com/KyberDot/infinidysk-bk/commit/f1e0572a2553121366f766cf9bf0d6d71909a24f))
* **import:** upgrade 1.x installs that keep their data in PostgreSQL ([#1815](https://github.com/KyberDot/infinidysk-bk/issues/1815)) ([6ee6cbf](https://github.com/KyberDot/infinidysk-bk/commit/6ee6cbfc686a4be55d4f04afcc4ce74af634d35a))
* **import:** verify playback and seeking for Decypharr files ([#2209](https://github.com/KyberDot/infinidysk-bk/issues/2209)) ([94c3d66](https://github.com/KyberDot/infinidysk-bk/commit/94c3d66f27d20ef89fe2c85675a1a2d7fd4cae82))
* **metrics:** log the observed RSS drop for idle memory trims ([#1968](https://github.com/KyberDot/infinidysk-bk/issues/1968)) ([89db517](https://github.com/KyberDot/infinidysk-bk/commit/89db51738ba6517c72f7972fbc3f7d6d68c13008))
* **mount:** let FUSE clients delete downloads in categories no Arr uses (experiment) ([#2155](https://github.com/KyberDot/infinidysk-bk/issues/2155)) ([5c8cfa3](https://github.com/KyberDot/infinidysk-bk/commit/5c8cfa3d7e10e79e8f9a3b9773be0b692363baac))
* **mount:** read history shows which app started ffmpeg or ffprobe ([#1791](https://github.com/KyberDot/infinidysk-bk/issues/1791)) ([25e114a](https://github.com/KyberDot/infinidysk-bk/commit/25e114ac59e4738f9594a30c4ccb30d98d945817))
* **mount:** traces and support packs show where playback start-up time goes ([#1923](https://github.com/KyberDot/infinidysk-bk/issues/1923)) ([53ba6cc](https://github.com/KyberDot/infinidysk-bk/commit/53ba6cc5a2b85afa898ae3902f04ce89186c8d22))
* **mount:** turn off the built-in FUSE mount when you do not need it, without warnings ([#1841](https://github.com/KyberDot/infinidysk-bk/issues/1841)) ([d721677](https://github.com/KyberDot/infinidysk-bk/commit/d721677513bc8f0e23005450114a2a6f93ea7379))
* **nntp:** 25 more providers to pick from when adding a server ([#1880](https://github.com/KyberDot/infinidysk-bk/issues/1880)) ([0bd13e8](https://github.com/KyberDot/infinidysk-bk/commit/0bd13e84efacfbafafffcf32b34fda42af8a9954))
* **nntp:** add the news-central.giganews.com server to the Giganews profile ([#1824](https://github.com/KyberDot/infinidysk-bk/issues/1824)) ([028d6fb](https://github.com/KyberDot/infinidysk-bk/commit/028d6fb3663d9a266396ecd39cf7cc17e94bb98d))
* **nntp:** route every Usenet provider connection through an optional SOCKS5 proxy ([#2021](https://github.com/KyberDot/infinidysk-bk/issues/2021)) ([7e1053a](https://github.com/KyberDot/infinidysk-bk/commit/7e1053af7f49b506907ba36b772eaab3221bf80e))
* **par2:** reconstruct and retain verified repair articles ([#1930](https://github.com/KyberDot/infinidysk-bk/issues/1930)) ([442e586](https://github.com/KyberDot/infinidysk-bk/commit/442e5865234e341165ddd340a26d360fe6061a19))
* **queue:** add a maintenance job to remove unread downloads in unowned categories ([#2056](https://github.com/KyberDot/infinidysk-bk/issues/2056)) ([b4c7688](https://github.com/KyberDot/infinidysk-bk/commit/b4c7688ff85aaf06302b1898711598d3ef5f4fb0))
* **queue:** import NZBs that contain another NZB ([#1875](https://github.com/KyberDot/infinidysk-bk/issues/1875)) ([db91586](https://github.com/KyberDot/infinidysk-bk/commit/db915861fa075483721e9cf1fd7ef6983e7016c2))
* **queue:** mark completed imports as seen without deleting history ([#2252](https://github.com/KyberDot/infinidysk-bk/issues/2252)) ([1b89dc9](https://github.com/KyberDot/infinidysk-bk/commit/1b89dc99526e1291915111d177ea87e8a7c59c5a))
* **queue:** reconstruct damaged sources and serve repaired bytes ([#1931](https://github.com/KyberDot/infinidysk-bk/issues/1931)) ([f9fa64d](https://github.com/KyberDot/infinidysk-bk/commit/f9fa64d5f3b635a4d0402073f44d9347805b7971))
* **queue:** stored RAR volumes inside an encrypted 7z now import as one playable video ([#2069](https://github.com/KyberDot/infinidysk-bk/issues/2069)) ([869d238](https://github.com/KyberDot/infinidysk-bk/commit/869d2386525b3c3f9c03571225ed34e59f8042c7))
* **sab:** answer the SAB API at /sabnzbd/api too ([#2143](https://github.com/KyberDot/infinidysk-bk/issues/2143)) ([23ba5a6](https://github.com/KyberDot/infinidysk-bk/commit/23ba5a62f3c45132f761d6c78ea08603a012dba8))
* **sab:** restore server_stats and warnings modes in the SABnzbd API ([#2199](https://github.com/KyberDot/infinidysk-bk/issues/2199)) ([ec1d454](https://github.com/KyberDot/infinidysk-bk/commit/ec1d454ab1b41e8a090a6791a41b35bc4f313ff8))
* **sab:** the API browser documents the SABnzbd API ([#2090](https://github.com/KyberDot/infinidysk-bk/issues/2090)) ([36ffb26](https://github.com/KyberDot/infinidysk-bk/commit/36ffb263c25391909e557e46851fce931fcc3d5e))
* **stream:** pin files to the disk cache for local playback ([#2212](https://github.com/KyberDot/infinidysk-bk/issues/2212)) ([ec4eea6](https://github.com/KyberDot/infinidysk-bk/commit/ec4eea6571d95763dc86981244a7695bb7ce3a0e))
* **ui:** add dismissible GitHub star notice ([#1944](https://github.com/KyberDot/infinidysk-bk/issues/1944)) ([b808f34](https://github.com/KyberDot/infinidysk-bk/commit/b808f345c625305b978eb4c06492c28253d37251))
* **ui:** add English (Straya), an opt-in joke language ([#2113](https://github.com/KyberDot/infinidysk-bk/issues/2113)) ([fbe6d2b](https://github.com/KyberDot/infinidysk-bk/commit/fbe6d2b474b118bbb5deae9c7aaa5414ca85f9dc)), closes [#2049](https://github.com/KyberDot/infinidysk-bk/issues/2049)
* **ui:** archive installs can update from the System page ([#2091](https://github.com/KyberDot/infinidysk-bk/issues/2091)) ([efaee23](https://github.com/KyberDot/infinidysk-bk/commit/efaee2387a53e76bd7b5e20f41589f1e89fe2170))
* **ui:** backups get their own settings page ([#1826](https://github.com/KyberDot/infinidysk-bk/issues/1826)) ([343cd7f](https://github.com/KyberDot/infinidysk-bk/commit/343cd7f3340c5a0b3320cdec91f65c8e6a54d058))
* **ui:** manage and test notification destinations in Settings ([#2243](https://github.com/KyberDot/infinidysk-bk/issues/2243)) ([4f56c9b](https://github.com/KyberDot/infinidysk-bk/commit/4f56c9b522ff916fce551abbc1659bcbe5c5eecd))
* **ui:** manage files in compact tree and list views with health filters ([#1546](https://github.com/KyberDot/infinidysk-bk/issues/1546)) ([d83a6c1](https://github.com/KyberDot/infinidysk-bk/commit/d83a6c10e5f5c7102930c8d947e136d8db500711))
* **ui:** overview activity shows download speed by workload as bars ([#1810](https://github.com/KyberDot/infinidysk-bk/issues/1810)) ([dfa8146](https://github.com/KyberDot/infinidysk-bk/commit/dfa81468bc7504bea4c00f7c3f4c3d83849ff93b))
* **ui:** remind you to remove 1.x data after the upgrade, with its estimated disk usage ([#1876](https://github.com/KyberDot/infinidysk-bk/issues/1876)) ([eebad20](https://github.com/KyberDot/infinidysk-bk/commit/eebad20e14e0e7739a50757a22e68000db5b99da))
* **ui:** remove files and whole folders straight from the Explorer row menu ([#2014](https://github.com/KyberDot/infinidysk-bk/issues/2014)) ([e934376](https://github.com/KyberDot/infinidysk-bk/commit/e93437634a6e6c75d7629dd2080669aa74da2036))
* **ui:** show what is new after an upgrade ([#2122](https://github.com/KyberDot/infinidysk-bk/issues/2122)) ([faa3ba8](https://github.com/KyberDot/infinidysk-bk/commit/faa3ba8f99fce9dce8d9addf32c613989be5dae6))
* **ui:** the admin UI is available in German, with a language choice in the account menu ([#2109](https://github.com/KyberDot/infinidysk-bk/issues/2109)) ([52ac9c0](https://github.com/KyberDot/infinidysk-bk/commit/52ac9c0269dcdb28d2d58e16134e28c1492da100))
* **ui:** the Queue link shows when a download needs you in the Arr ([#1849](https://github.com/KyberDot/infinidysk-bk/issues/1849)) ([2c1a095](https://github.com/KyberDot/infinidysk-bk/commit/2c1a0953d2aa2a3c06f1044a8255c07dad959b22))
* **ui:** the queue no longer shows failed imports older than a day unless you filter for them ([#1865](https://github.com/KyberDot/infinidysk-bk/issues/1865)) ([2db9609](https://github.com/KyberDot/infinidysk-bk/commit/2db96096a071f31edf0ce38ee0be21bd3175b30c))
* **webdav:** delete downloads in categories no Arr uses from a file manager (experiment) ([#2144](https://github.com/KyberDot/infinidysk-bk/issues/2144)) ([a9c4709](https://github.com/KyberDot/infinidysk-bk/commit/a9c4709436ef17a580b92c6e99bf2b507d51e7f0))
* **webdav:** let remote rclone mounts see library changes before their cache expires ([#1946](https://github.com/KyberDot/infinidysk-bk/issues/1946)) ([e86be34](https://github.com/KyberDot/infinidysk-bk/commit/e86be34153418790d540c724a671913b881fb16b))
* **webdav:** stream traces separate connection, permit, and failed-attempt waits per request ([#1661](https://github.com/KyberDot/infinidysk-bk/issues/1661)) ([738a87c](https://github.com/KyberDot/infinidysk-bk/commit/738a87cd966b6db15d87c7199da30d8a1be8b7e2))
* **webdav:** stream traces show what each playback stall was waiting on ([#1674](https://github.com/KyberDot/infinidysk-bk/issues/1674)) ([9fd1869](https://github.com/KyberDot/infinidysk-bk/commit/9fd1869d6d35876f71541de222383ef9dc511636))


### Bug Fixes

* **api:** an unresponsive STRM folder no longer freezes settings and the SAB API ([#1795](https://github.com/KyberDot/infinidysk-bk/issues/1795)) ([a7eb784](https://github.com/KyberDot/infinidysk-bk/commit/a7eb784e4e39b7db6850817a00bac2ef3b2b1332))
* **api:** Arrs that start after InfiniDysk now connect without a restart ([#1806](https://github.com/KyberDot/infinidysk-bk/issues/1806)) ([ba4972f](https://github.com/KyberDot/infinidysk-bk/commit/ba4972f6a813f765cb49847098e489644735b9d9))
* **api:** group completed import notifications in 30-second windows ([#2262](https://github.com/KyberDot/infinidysk-bk/issues/2262)) ([861327c](https://github.com/KyberDot/infinidysk-bk/commit/861327cf3bbf624561e971fd1b316cd791c72a42))
* **api:** idle memory trim no longer stays blocked by files that are opened but not read ([#1962](https://github.com/KyberDot/infinidysk-bk/issues/1962)) ([7831229](https://github.com/KyberDot/infinidysk-bk/commit/78312298cf3877bcaaeb9f77c93cc191f29f08e8))
* **api:** link the update notice to the release notes of the newer tag ([#1860](https://github.com/KyberDot/infinidysk-bk/issues/1860)) ([005812a](https://github.com/KyberDot/infinidysk-bk/commit/005812a4248f4d5685257dd76dbb429181e4aff2))
* **api:** prevent provider speed tests from failing early or burning data on small budgets ([#2269](https://github.com/KyberDot/infinidysk-bk/issues/2269)) ([4a32711](https://github.com/KyberDot/infinidysk-bk/commit/4a327115970b2d6d8ee9b5f0f742ecfb86828020))
* **api:** return JSON 401/404 for unknown /api/v1 paths ([#2259](https://github.com/KyberDot/infinidysk-bk/issues/2259)) ([2f3ade0](https://github.com/KyberDot/infinidysk-bk/commit/2f3ade076a736cab0f19add4f66c01e39896ccaa)), closes [#2257](https://github.com/KyberDot/infinidysk-bk/issues/2257)
* **api:** say that the previous version was put back by hand after a failed update ([#2097](https://github.com/KyberDot/infinidysk-bk/issues/2097)) ([e4a6cfb](https://github.com/KyberDot/infinidysk-bk/commit/e4a6cfbcfd6b5b0ed098f029e156a804c3f65e08))
* **api:** support bundles no longer leak API keys spelled with a hyphen or other common names ([#2003](https://github.com/KyberDot/infinidysk-bk/issues/2003)) ([3ff7678](https://github.com/KyberDot/infinidysk-bk/commit/3ff76785f5d14d252e0dd95ba8764c9c3f7af6b9))
* **archive:** malformed 7z headers can no longer allocate unbounded memory ([#2173](https://github.com/KyberDot/infinidysk-bk/issues/2173)) ([c9ce74c](https://github.com/KyberDot/infinidysk-bk/commit/c9ce74ccfd19ed7f62cdd12252f9e20c5d59f6dc))
* **archive:** malformed 7z headers can no longer hang or exhaust memory during import ([#1794](https://github.com/KyberDot/infinidysk-bk/issues/1794)) ([7091745](https://github.com/KyberDot/infinidysk-bk/commit/7091745063ffba6feb7826191f9fea16a219be54))
* **archive:** stop 7-byte 7z integers from shifting past u8 width ([#2177](https://github.com/KyberDot/infinidysk-bk/issues/2177)) ([38edc13](https://github.com/KyberDot/infinidysk-bk/commit/38edc1345c4ed25bea1abba7a797791b24b8010a))
* **arr:** a season pack at the end of a very long Arr queue is no longer judged on part of its episodes ([#2032](https://github.com/KyberDot/infinidysk-bk/issues/2032)) ([9058550](https://github.com/KyberDot/infinidysk-bk/commit/9058550e8af2cc641c5bbcc47c1aefe16c7e4bce))
* **arr:** extend whole-library request timeouts to three minutes ([#1896](https://github.com/KyberDot/infinidysk-bk/issues/1896)) ([6cd716a](https://github.com/KyberDot/infinidysk-bk/commit/6cd716aec53d62b79f1bac4c29c173f648b8cd4a))
* **arr:** files imported by a second Arr are no longer deleted by cleanup of the first ([#1802](https://github.com/KyberDot/infinidysk-bk/issues/1802)) ([3464a0c](https://github.com/KyberDot/infinidysk-bk/commit/3464a0c14d3f0187e113c962b132e267c42ec5de))
* **arr:** Radarr and other Arrs save the infinidysk webhook even when they cannot reach it yet ([#1861](https://github.com/KyberDot/infinidysk-bk/issues/1861)) ([e3e0507](https://github.com/KyberDot/infinidysk-bk/commit/e3e0507366d9e17abda275018644d3aa92f069f2))
* **arr:** show when an Arr queue is too long to read in full ([#2031](https://github.com/KyberDot/infinidysk-bk/issues/2031)) ([5064137](https://github.com/KyberDot/infinidysk-bk/commit/5064137acd4384d818e2bf7e710cf4e846fc66f1))
* **arr:** skip the automatic-search wait when no release was blocklisted ([#1817](https://github.com/KyberDot/infinidysk-bk/issues/1817)) ([23be919](https://github.com/KyberDot/infinidysk-bk/commit/23be9194448dbb028bee7cb4c21378f2357610c2))
* **arr:** Sonarr repairs no longer resolve to a different series whose folder name shares a prefix ([#1620](https://github.com/KyberDot/infinidysk-bk/issues/1620)) ([c4a4229](https://github.com/KyberDot/infinidysk-bk/commit/c4a422939288bd5d523b2886f405838ded98ae5e))
* **arr:** stop false "Imports are taking longer than expected" alerts ([#1673](https://github.com/KyberDot/infinidysk-bk/issues/1673)) ([34a32e2](https://github.com/KyberDot/infinidysk-bk/commit/34a32e2abad8a8f23b0f2b7d03ce5d9232e0e55f))
* **arr:** treat a connection the Arr drops mid-request as transient ([#1890](https://github.com/KyberDot/infinidysk-bk/issues/1890)) ([766acc2](https://github.com/KyberDot/infinidysk-bk/commit/766acc2d3aecb8a4ca50cc2e8f3654b188cb31b0))
* **auth:** repeated wrong passwords now slow down sign-in from that client ([#2001](https://github.com/KyberDot/infinidysk-bk/issues/2001)) ([071aca7](https://github.com/KyberDot/infinidysk-bk/commit/071aca7036623640fc67d7fcbb8deb76850fdd97))
* **db:** a download that returns to history while remove unlinked files runs is kept on PostgreSQL ([#2017](https://github.com/KyberDot/infinidysk-bk/issues/2017)) ([c43d1d4](https://github.com/KyberDot/infinidysk-bk/commit/c43d1d4bc9861094bd7b7eca737cf98fa70655c2))
* **db:** cleanup runs on SQLite no longer stop when other work writes to the database ([#1840](https://github.com/KyberDot/infinidysk-bk/issues/1840)) ([6d676ab](https://github.com/KyberDot/infinidysk-bk/commit/6d676ab28a308139bcf8c3d12e3446c91fd11837))
* **db:** failed maintenance runs and API errors now say what the database reported ([#1839](https://github.com/KyberDot/infinidysk-bk/issues/1839)) ([43ac7fd](https://github.com/KyberDot/infinidysk-bk/commit/43ac7fd1f399ef79ae9032c01e4276ef487a3924))
* **db:** fold names in Rust for searches and sibling-name checks ([#2010](https://github.com/KyberDot/infinidysk-bk/issues/2010)) ([aa4946b](https://github.com/KyberDot/infinidysk-bk/commit/aa4946b083409f2b1eaec08823fba176fce452ad))
* **db:** keep PostgreSQL passwords out of error messages ([#2064](https://github.com/KyberDot/infinidysk-bk/issues/2064)) ([157bf2b](https://github.com/KyberDot/infinidysk-bk/commit/157bf2bc3817d756826ae6e4352d0e9f3f33db5a))
* **db:** no SQLite WAL file is left behind after shutdown or a failed database open ([#2078](https://github.com/KyberDot/infinidysk-bk/issues/2078)) ([1631e7d](https://github.com/KyberDot/infinidysk-bk/commit/1631e7d0d8c4256cf131d307923da7668577a326))
* **db:** prevent intermittent file deletion failures on SQLite ([#2226](https://github.com/KyberDot/infinidysk-bk/issues/2226)) ([a6bb523](https://github.com/KyberDot/infinidysk-bk/commit/a6bb523275a2bee4c1de69df9212544336e9217b))
* **db:** recheck pending history cleanup under the SQLite write lock ([#1599](https://github.com/KyberDot/infinidysk-bk/issues/1599)) ([e3f079d](https://github.com/KyberDot/infinidysk-bk/commit/e3f079d2ac937d4deb3eab4097ae2ec7a53fa80a))
* **db:** release transaction locks before returning when a database update is skipped ([#2198](https://github.com/KyberDot/infinidysk-bk/issues/2198)) ([6707108](https://github.com/KyberDot/infinidysk-bk/commit/6707108fd3b75880cf17b8d0545c8a498afd471f))
* **deps:** Bump @tanstack/react-query ([#1778](https://github.com/KyberDot/infinidysk-bk/issues/1778)) ([10fba4d](https://github.com/KyberDot/infinidysk-bk/commit/10fba4df44c845d95975ee19ab52706b5ee3536e))
* **deps:** Bump advanced-security/component-detection-dependency-submission-action ([#1682](https://github.com/KyberDot/infinidysk-bk/issues/1682)) ([6d21118](https://github.com/KyberDot/infinidysk-bk/commit/6d21118d4136f95784bd0743bee2e511abb671fe))
* **deps:** Bump body-parser from 2.3.0 to 2.4.0 in /frontend ([#1742](https://github.com/KyberDot/infinidysk-bk/issues/1742)) ([a77b5ff](https://github.com/KyberDot/infinidysk-bk/commit/a77b5ffb36a09f3de5f33e53a0a2cdc54ca13222))
* **deps:** Bump brace-expansion from 2.1.4 to 2.1.7 in /frontend ([#1603](https://github.com/KyberDot/infinidysk-bk/issues/1603)) ([de57eb3](https://github.com/KyberDot/infinidysk-bk/commit/de57eb3f12a07fed14ff1306a3e6a434dad2ca78))
* **deps:** Bump cross-spawn from 7.0.6 to 7.1.2 in /ui ([#2046](https://github.com/KyberDot/infinidysk-bk/issues/2046)) ([72fae40](https://github.com/KyberDot/infinidysk-bk/commit/72fae40e8f1cae83917e12e6c00a955a1c473dad))
* **deps:** Bump dotnet-stryker from 4.16.0 to 5.0.0 ([#1480](https://github.com/KyberDot/infinidysk-bk/issues/1480)) ([a914b40](https://github.com/KyberDot/infinidysk-bk/commit/a914b4092173632852f2a2aa80204e9d1c21253f))
* **deps:** Bump encoding_rs ([#2052](https://github.com/KyberDot/infinidysk-bk/issues/2052)) ([4ce1b8f](https://github.com/KyberDot/infinidysk-bk/commit/4ce1b8fbd36b474590967c7b921611996a7982b9))
* **deps:** Bump fast-uri from 3.1.8 to 3.1.9 in /frontend ([#1743](https://github.com/KyberDot/infinidysk-bk/issues/1743)) ([ff0f4d3](https://github.com/KyberDot/infinidysk-bk/commit/ff0f4d36391d5de58ba7ac3c87194e861bf556f9))
* **deps:** Bump fast-uri from 3.1.8 to 3.1.9 in /ui ([#1784](https://github.com/KyberDot/infinidysk-bk/issues/1784)) ([7a4df2b](https://github.com/KyberDot/infinidysk-bk/commit/7a4df2bb218acfb52c4473b2d7d2b0669956abba))
* **deps:** Bump fuse3 from 0.9.0 to 0.10.0 ([#1873](https://github.com/KyberDot/infinidysk-bk/issues/1873)) ([6ef351a](https://github.com/KyberDot/infinidysk-bk/commit/6ef351a177ab9e950ddaf4e6e8229990c56cdcf5))
* **deps:** Bump github/codeql-action ([#1629](https://github.com/KyberDot/infinidysk-bk/issues/1629)) ([3544821](https://github.com/KyberDot/infinidysk-bk/commit/3544821965cf2c5cb8d4d27cfe3c628eafc70223))
* **deps:** Bump github/codeql-action ([#1758](https://github.com/KyberDot/infinidysk-bk/issues/1758)) ([0ac3c86](https://github.com/KyberDot/infinidysk-bk/commit/0ac3c8685f0b951fff2f6b3dfbaa2b3b93f70522))
* **deps:** Bump ip-address from 10.4.0 to 10.7.2 in /frontend ([#1596](https://github.com/KyberDot/infinidysk-bk/issues/1596)) ([be46762](https://github.com/KyberDot/infinidysk-bk/commit/be46762a65c69f7c4a41c52ff83b15adaa906f4b))
* **deps:** Bump ip-address from 10.7.2 to 10.7.5 in /frontend ([#1744](https://github.com/KyberDot/infinidysk-bk/issues/1744)) ([6fac334](https://github.com/KyberDot/infinidysk-bk/commit/6fac33411bcc87b06bbadd543778eeea5e007c36))
* **deps:** Bump ipnet ([#2041](https://github.com/KyberDot/infinidysk-bk/issues/2041)) ([c886451](https://github.com/KyberDot/infinidysk-bk/commit/c88645166fd1cc5cff4f0b53dbf8591f27f26e7e))
* **deps:** Bump jiff from 0.2.46 to 1.0.1 ([#1953](https://github.com/KyberDot/infinidysk-bk/issues/1953)) ([d7be5de](https://github.com/KyberDot/infinidysk-bk/commit/d7be5dea9afc974e9e9c07846fe78a6c7a02c0a3))
* **deps:** Bump lucide-react in /ui in the npm-minor-patch group ([#2039](https://github.com/KyberDot/infinidysk-bk/issues/2039)) ([fd49b76](https://github.com/KyberDot/infinidysk-bk/commit/fd49b76ed608dcd2843216c25929f1b5ab5c2e82))
* **deps:** Bump minimatch from 11.0.9 to 11.0.10 in /ui ([#2100](https://github.com/KyberDot/infinidysk-bk/issues/2100)) ([9412056](https://github.com/KyberDot/infinidysk-bk/commit/9412056c6686c0643f8f4ddba53f507fab45e79a))
* **deps:** Bump nix from 0.31.3 to 0.32.0 ([#1945](https://github.com/KyberDot/infinidysk-bk/issues/1945)) ([bfe39f0](https://github.com/KyberDot/infinidysk-bk/commit/bfe39f0315a1dffec0eb521ae0741ba7cc3bdbb9))
* **deps:** Bump NUnit from 4.6.1 to 5.0.0 ([#1644](https://github.com/KyberDot/infinidysk-bk/issues/1644)) ([a13d490](https://github.com/KyberDot/infinidysk-bk/commit/a13d49088fc8534c97364badab0f38f538331750))
* **deps:** Bump proxy-addr from 2.0.7 to 2.0.8 in /frontend ([#1647](https://github.com/KyberDot/infinidysk-bk/issues/1647)) ([a03cd96](https://github.com/KyberDot/infinidysk-bk/commit/a03cd96e4ff4fb1f224c359e975a02ddedac174a))
* **deps:** Bump qs from 6.16.0 to 6.17.1 in /ui ([#1785](https://github.com/KyberDot/infinidysk-bk/issues/1785)) ([d52c2fb](https://github.com/KyberDot/infinidysk-bk/commit/d52c2fb8b10f6b305b6f19cf22cd6906a2656927))
* **deps:** Bump rcgen ([#2129](https://github.com/KyberDot/infinidysk-bk/issues/2129)) ([484fb9b](https://github.com/KyberDot/infinidysk-bk/commit/484fb9b479fd80184fbd0f7d738efe5db0e72fa4))
* **deps:** Bump serde_json ([#2161](https://github.com/KyberDot/infinidysk-bk/issues/2161)) ([4047749](https://github.com/KyberDot/infinidysk-bk/commit/4047749eea8709bb75f0137015421baa421555f0))
* **deps:** Bump source-map-js from 1.2.1 to 1.2.2 in /frontend ([#1648](https://github.com/KyberDot/infinidysk-bk/issues/1648)) ([44428f2](https://github.com/KyberDot/infinidysk-bk/commit/44428f2a76fc50b9dd2ea6e49543f61ed2b3ee33))
* **deps:** Bump systeminformation from 5.33.15 to 5.33.19 in /ui ([#1786](https://github.com/KyberDot/infinidysk-bk/issues/1786)) ([608ade1](https://github.com/KyberDot/infinidysk-bk/commit/608ade139964120ef798b7758b86b815e0ccb51a))
* **deps:** Bump the cargo-minor-patch group across 1 directory with 4 updates ([#1941](https://github.com/KyberDot/infinidysk-bk/issues/1941)) ([381efaf](https://github.com/KyberDot/infinidysk-bk/commit/381efaff0df9cc6f4a1dc65503020f20da13a65e))
* **deps:** Bump the cargo-minor-patch group across 1 directory with 5 updates ([#2197](https://github.com/KyberDot/infinidysk-bk/issues/2197)) ([fc7afd1](https://github.com/KyberDot/infinidysk-bk/commit/fc7afd1adf455dd9ebf980fc947369c004424b50))
* **deps:** Bump the cargo-minor-patch group with 2 updates ([#1922](https://github.com/KyberDot/infinidysk-bk/issues/1922)) ([60f2744](https://github.com/KyberDot/infinidysk-bk/commit/60f274471dded75fe5b62e0f24ef2207031cbb04))
* **deps:** Bump the cargo-minor-patch group with 2 updates ([#2099](https://github.com/KyberDot/infinidysk-bk/issues/2099)) ([04cbd1a](https://github.com/KyberDot/infinidysk-bk/commit/04cbd1ab34497edb31198c458b175816506c07b5))
* **deps:** Bump the cargo-minor-patch group with 3 updates ([#1936](https://github.com/KyberDot/infinidysk-bk/issues/1936)) ([1ff92fd](https://github.com/KyberDot/infinidysk-bk/commit/1ff92fd84d54d693856f265b9060861857c5c732))
* **deps:** Bump the cargo-minor-patch group with 3 updates ([#1952](https://github.com/KyberDot/infinidysk-bk/issues/1952)) ([b3c10d0](https://github.com/KyberDot/infinidysk-bk/commit/b3c10d008deba993956cd424621db6548efeede9))
* **deps:** Bump the cargo-minor-patch group with 3 updates ([#2180](https://github.com/KyberDot/infinidysk-bk/issues/2180)) ([2ec5abe](https://github.com/KyberDot/infinidysk-bk/commit/2ec5abe8cbc14e8039ef5dfb7ab779ad6d731975))
* **deps:** Bump the cargo-minor-patch group with 4 updates ([#1872](https://github.com/KyberDot/infinidysk-bk/issues/1872)) ([fc62ad5](https://github.com/KyberDot/infinidysk-bk/commit/fc62ad52f375ac8dd5773a977a171986c66d1cf3))
* **deps:** Bump the cargo-minor-patch group with 5 updates ([#2250](https://github.com/KyberDot/infinidysk-bk/issues/2250)) ([56d0928](https://github.com/KyberDot/infinidysk-bk/commit/56d09281a71ac632a79335d363acb7b4c1a9f17d))
* **deps:** Bump the cargo-minor-patch group with 8 updates ([#1978](https://github.com/KyberDot/infinidysk-bk/issues/1978)) ([b72ffe2](https://github.com/KyberDot/infinidysk-bk/commit/b72ffe2eab9a1001dc80618e33cac9c11ecb36c8))
* **deps:** Bump the github-actions group across 1 directory with 2 updates ([#1722](https://github.com/KyberDot/infinidysk-bk/issues/1722)) ([4dd62f6](https://github.com/KyberDot/infinidysk-bk/commit/4dd62f669fdd287308f03091c8bbdf1f1c3c0124))
* **deps:** Bump the npm-minor-and-patch group ([#1681](https://github.com/KyberDot/infinidysk-bk/issues/1681)) ([a3c3a8b](https://github.com/KyberDot/infinidysk-bk/commit/a3c3a8b9f3f28a6be3673e12b7eb74da4111c56c))
* **deps:** Bump the npm-minor-and-patch group ([#1757](https://github.com/KyberDot/infinidysk-bk/issues/1757)) ([2dc8b53](https://github.com/KyberDot/infinidysk-bk/commit/2dc8b5338a06d217159c1a0092365ad6620954b9))
* **deps:** Bump the npm-minor-and-patch group across 1 directory with 15 updates ([#1736](https://github.com/KyberDot/infinidysk-bk/issues/1736)) ([af69ab9](https://github.com/KyberDot/infinidysk-bk/commit/af69ab9a3db5d96d3e8e3a6e51b9b655fe237235))
* **deps:** Bump the npm-minor-and-patch group across 1 directory with 8 updates ([#1601](https://github.com/KyberDot/infinidysk-bk/issues/1601)) ([aec5115](https://github.com/KyberDot/infinidysk-bk/commit/aec511538fb6e3ccc4d6abc74d5f69292dfb5745))
* **deps:** Bump the npm-minor-and-patch group across 1 directory with 9 updates ([#1642](https://github.com/KyberDot/infinidysk-bk/issues/1642)) ([1709f13](https://github.com/KyberDot/infinidysk-bk/commit/1709f1385702967b5d6a6f44c0c0a3160908615b))
* **deps:** Bump the npm-minor-patch group in /ui with 2 updates ([#1940](https://github.com/KyberDot/infinidysk-bk/issues/1940)) ([2de00c3](https://github.com/KyberDot/infinidysk-bk/commit/2de00c3ec4ebf141ea6c52a77a121f8eb4f1d83f))
* **deps:** Bump the npm-minor-patch group in /ui with 3 updates ([#1844](https://github.com/KyberDot/infinidysk-bk/issues/1844)) ([ba17029](https://github.com/KyberDot/infinidysk-bk/commit/ba17029c9e28fd63a39ec257dbbed551f71c31cb))
* **deps:** Bump the npm-minor-patch group in /ui with 3 updates ([#1950](https://github.com/KyberDot/infinidysk-bk/issues/1950)) ([ceb9ad7](https://github.com/KyberDot/infinidysk-bk/commit/ceb9ad7cbe82d224b285fb31a8eb5083061a36c6))
* **deps:** Bump the npm-minor-patch group in /ui with 4 updates ([#1869](https://github.com/KyberDot/infinidysk-bk/issues/1869)) ([6bb8e3a](https://github.com/KyberDot/infinidysk-bk/commit/6bb8e3a56d213f1a6e0364241e6a7b72b45e1136))
* **deps:** Bump the npm-minor-patch group in /ui with 4 updates ([#2111](https://github.com/KyberDot/infinidysk-bk/issues/2111)) ([07c493c](https://github.com/KyberDot/infinidysk-bk/commit/07c493cc42a0b84563e90534c7a04a161f8b3e36))
* **deps:** Bump the npm-minor-patch group in /ui with 4 updates ([#2128](https://github.com/KyberDot/infinidysk-bk/issues/2128)) ([a5fb4db](https://github.com/KyberDot/infinidysk-bk/commit/a5fb4db8aa8caeba2b0fec8be4bff1eb81b1b2b7))
* **deps:** Bump the npm-minor-patch group in /ui with 4 updates ([#2160](https://github.com/KyberDot/infinidysk-bk/issues/2160)) ([3f0da05](https://github.com/KyberDot/infinidysk-bk/commit/3f0da057a861b9eba7f75294b16b909efad47df4))
* **deps:** Bump the npm-minor-patch group in /ui with 4 updates ([#2169](https://github.com/KyberDot/infinidysk-bk/issues/2169)) ([5b67453](https://github.com/KyberDot/infinidysk-bk/commit/5b6745392d0e6b63e6f768c2859c513bdeda9cbc))
* **deps:** Bump the npm-minor-patch group in /ui with 4 updates ([#2190](https://github.com/KyberDot/infinidysk-bk/issues/2190)) ([606ff45](https://github.com/KyberDot/infinidysk-bk/commit/606ff458f2232242fff5536a99e719ba344c8e65))
* **deps:** Bump the npm-minor-patch group in /ui with 5 updates ([#2249](https://github.com/KyberDot/infinidysk-bk/issues/2249)) ([6d7934c](https://github.com/KyberDot/infinidysk-bk/commit/6d7934c0cc79c4b2f84ecb1c63c1742d2c5ad80d))
* **deps:** Bump the npm-minor-patch group in /ui with 6 updates ([#1935](https://github.com/KyberDot/infinidysk-bk/issues/1935)) ([7156d0c](https://github.com/KyberDot/infinidysk-bk/commit/7156d0c6c55947ed0d400e3e40f6571d41ea8887))
* **deps:** Bump the npm-minor-patch group in /ui with 6 updates ([#1979](https://github.com/KyberDot/infinidysk-bk/issues/1979)) ([be6c714](https://github.com/KyberDot/infinidysk-bk/commit/be6c714851d2f6fac565b9d5c95be01f2867e877))
* **deps:** Bump the nuget-minor-and-patch group with 1 update ([#1602](https://github.com/KyberDot/infinidysk-bk/issues/1602)) ([edb7aa4](https://github.com/KyberDot/infinidysk-bk/commit/edb7aa475cd38c35f4f158a58bde0a5e59c82168))
* **deps:** Bump the nuget-minor-and-patch group with 1 update ([#1756](https://github.com/KyberDot/infinidysk-bk/issues/1756)) ([11de8f1](https://github.com/KyberDot/infinidysk-bk/commit/11de8f190c5df5bb0684a508660e42ccd73ff1b7))
* **deps:** Bump the nuget-minor-and-patch group with 11 updates ([#1737](https://github.com/KyberDot/infinidysk-bk/issues/1737)) ([635eb22](https://github.com/KyberDot/infinidysk-bk/commit/635eb22a5c2d586ffdb40b14fc07c91857533dff))
* **deps:** Bump the nuget-minor-and-patch group with 2 updates ([#1683](https://github.com/KyberDot/infinidysk-bk/issues/1683)) ([45f35b5](https://github.com/KyberDot/infinidysk-bk/commit/45f35b5b300181e3df483ddb542c0bdf0b59b072))
* **deps:** Bump the react-router group across 1 directory with 5 updates ([#1531](https://github.com/KyberDot/infinidysk-bk/issues/1531)) ([0d75b5d](https://github.com/KyberDot/infinidysk-bk/commit/0d75b5d15c40c35cae092797877bc735afb94bb9))
* **deps:** Bump the react-router group in /frontend with 5 updates ([#1755](https://github.com/KyberDot/infinidysk-bk/issues/1755)) ([10e0f7a](https://github.com/KyberDot/infinidysk-bk/commit/10e0f7af802f01bf6f50c2920ba658747f0f1129))
* **deps:** Bump vite from 8.3.2 to 8.3.4 in /frontend ([#1727](https://github.com/KyberDot/infinidysk-bk/issues/1727)) ([62c1458](https://github.com/KyberDot/infinidysk-bk/commit/62c14587feac77d3ab630b960094e07e61ee067a))
* **deps:** Bump xunit.runner.visualstudio from 3.1.5 to 4.0.1 ([#1723](https://github.com/KyberDot/infinidysk-bk/issues/1723)) ([b7f3299](https://github.com/KyberDot/infinidysk-bk/commit/b7f3299c7a8d9a7073efc76518c0011046b8382f))
* **deps:** Bump xunit.v3 from 3.2.2 to 4.0.1 ([#1534](https://github.com/KyberDot/infinidysk-bk/issues/1534)) ([8eea89a](https://github.com/KyberDot/infinidysk-bk/commit/8eea89a20e5af9d05bdaa283d1b3e99d60e5ae86))
* **deps:** Bump zensical from 0.0.62 to 0.0.64 in the docs-python group ([#1600](https://github.com/KyberDot/infinidysk-bk/issues/1600)) ([8064d1e](https://github.com/KyberDot/infinidysk-bk/commit/8064d1e029d8bb5561e2ce6b259d3ab4026d2e47))
* **deps:** Bump zensical from 0.0.64 to 0.0.65 in the docs-python group ([#1626](https://github.com/KyberDot/infinidysk-bk/issues/1626)) ([0ad6d23](https://github.com/KyberDot/infinidysk-bk/commit/0ad6d23b82c1a578da68831febf7a1f343a1a96c))
* **deps:** Bump zensical from 0.0.65 to 0.0.66 in the docs-python group ([#1641](https://github.com/KyberDot/infinidysk-bk/issues/1641)) ([a388993](https://github.com/KyberDot/infinidysk-bk/commit/a3889933ca1ec87917c72ffb1f4c624d204eec90))
* **deps:** Bump zensical from 0.0.66 to 0.0.67 in the docs-python group ([#1680](https://github.com/KyberDot/infinidysk-bk/issues/1680)) ([c1df5ae](https://github.com/KyberDot/infinidysk-bk/commit/c1df5ae6882c6bb21a5fef0b7fd89d6f3bb5fc99))
* **deps:** update curve25519-dalek to 5.1.0 and sha2 to 0.11.3 ([#1994](https://github.com/KyberDot/infinidysk-bk/issues/1994)) ([e10392e](https://github.com/KyberDot/infinidysk-bk/commit/e10392eb416222ef1b8d334eff4353e167fff0fc))
* **deps:** update infinidysk-fuse to 0.12.0 ([#2020](https://github.com/KyberDot/infinidysk-bk/issues/2020)) ([2624fee](https://github.com/KyberDot/infinidysk-bk/commit/2624feeb730553f3a3a83fd5ed1b0fa77b7b161c))
* **deps:** update libsqlite3-sys and remove its advisory waiver ([#1959](https://github.com/KyberDot/infinidysk-bk/issues/1959)) ([6467f00](https://github.com/KyberDot/infinidysk-bk/commit/6467f002ba063d507d62ca52f873834eeab4042f))
* **deps:** update pin-project-lite to 0.2.19 ([#2059](https://github.com/KyberDot/infinidysk-bk/issues/2059)) ([149dff1](https://github.com/KyberDot/infinidysk-bk/commit/149dff1de4bef44a949f0bfecddbb797d72da9b5))
* **docker:** copy vendored crates before cargo chef cook ([#2103](https://github.com/KyberDot/infinidysk-bk/issues/2103)) ([b3e6e79](https://github.com/KyberDot/infinidysk-bk/commit/b3e6e79d43cb0682b2351b97a99a4f02df7b95a3))
* **docker:** preserve the v prefix on rolling release tags ([#2045](https://github.com/KyberDot/infinidysk-bk/issues/2045)) ([5c4b74b](https://github.com/KyberDot/infinidysk-bk/commit/5c4b74b6ad4c3939f6ab19e8b538d94a283e8295))
* faster UI loads, clean release notes, full app names and a clearer Queue "mark as seen" ([#2267](https://github.com/KyberDot/infinidysk-bk/issues/2267)) ([e0e9b79](https://github.com/KyberDot/infinidysk-bk/commit/e0e9b7929b36d38769c21bc0955c1c9184c98742))
* **health:** a playback problem no longer erases damage a health check had just recorded ([#2023](https://github.com/KyberDot/infinidysk-bk/issues/2023)) ([55c3ff3](https://github.com/KyberDot/infinidysk-bk/commit/55c3ff34912149ff2f7e6ae0f954ed7499fa023c))
* **health:** a provider outage no longer marks good files as damaged ([#1829](https://github.com/KyberDot/infinidysk-bk/issues/1829)) ([e8963ed](https://github.com/KyberDot/infinidysk-bk/commit/e8963edac9355be750a6073988403993cd3986a9))
* **health:** a restart no longer blocklists a repair's release again in its Arr ([#2007](https://github.com/KyberDot/infinidysk-bk/issues/2007)) ([635bd8a](https://github.com/KyberDot/infinidysk-bk/commit/635bd8aec0cf575db369807b377388d93e81cfc7))
* **health:** broken files from an Arr that cannot repair them are kept for you instead of deleted ([#1837](https://github.com/KyberDot/infinidysk-bk/issues/1837)) ([c3bd0ba](https://github.com/KyberDot/infinidysk-bk/commit/c3bd0baf90b13846da6aca35e26f945b106385e4))
* **health:** check MP4 container structure for files stored in encrypted archive slices ([#2157](https://github.com/KyberDot/infinidysk-bk/issues/2157)) ([750515b](https://github.com/KyberDot/infinidysk-bk/commit/750515bc1dd6ea7d2954636a4621e8d7f5c489a2))
* **health:** check suspect files before new imports once confirmation is due ([#2012](https://github.com/KyberDot/infinidysk-bk/issues/2012)) ([b42615e](https://github.com/KyberDot/infinidysk-bk/commit/b42615ed372439be8da49bd6bc9787a64a2678cb))
* **health:** files PAR2 cannot repair are no longer stuck behind other PAR2 repairs ([#1761](https://github.com/KyberDot/infinidysk-bk/issues/1761)) ([afa599d](https://github.com/KyberDot/infinidysk-bk/commit/afa599d255bc9c0751a4b3ceccaf2d91d75382e1))
* **health:** files replaced by Sonarr/Radarr upgrades no longer pile up as "Not library linked" ([#1754](https://github.com/KyberDot/infinidysk-bk/issues/1754)) ([b1578be](https://github.com/KyberDot/infinidysk-bk/commit/b1578be2038e97692d4c53b16c5ae2ba4c894d31))
* **health:** forget the streaks of deleted files ([#1905](https://github.com/KyberDot/infinidysk-bk/issues/1905)) ([4e1b17a](https://github.com/KyberDot/infinidysk-bk/commit/4e1b17a50a2325beca21439b8f62af52b7c1564c))
* **health:** health checks no longer appear stuck at 0% for hours on dead releases ([#1611](https://github.com/KyberDot/infinidysk-bk/issues/1611)) ([8927443](https://github.com/KyberDot/infinidysk-bk/commit/89274437e7396804e7d2a3419e14927b045e02c8))
* **health:** hold the write permit only while health work writes ([#1868](https://github.com/KyberDot/infinidysk-bk/issues/1868)) ([07a61e5](https://github.com/KyberDot/infinidysk-bk/commit/07a61e5c2edf9b2009357f587b46fc7c841b1ee5))
* **health:** initialize the playback repair trigger before serving requests ([#1705](https://github.com/KyberDot/infinidysk-bk/issues/1705)) ([18a0c4b](https://github.com/KyberDot/infinidysk-bk/commit/18a0c4bf0448ddf02c329ac12a613fcce8b33caf))
* **health:** keep accepted Arr replacements in history after playback reports damage ([#2225](https://github.com/KyberDot/infinidysk-bk/issues/2225)) ([b12b8ad](https://github.com/KyberDot/infinidysk-bk/commit/b12b8ad2860468669d7d9a022a6723681eea1cfa))
* **health:** keep broken Sportarr downloads for manual action ([#2206](https://github.com/KyberDot/infinidysk-bk/issues/2206)) ([77b5d0b](https://github.com/KyberDot/infinidysk-bk/commit/77b5d0b49adb8012dbba11bfaa46a9f4ef1b580b))
* **health:** keep files available between playback requests ([#2230](https://github.com/KyberDot/infinidysk-bk/issues/2230)) ([be73ce7](https://github.com/KyberDot/infinidysk-bk/commit/be73ce7a2257098abe962e3641244076825ee638))
* **health:** keep playback damage visible when a health check finishes late ([#2217](https://github.com/KyberDot/infinidysk-bk/issues/2217)) ([b57765a](https://github.com/KyberDot/infinidysk-bk/commit/b57765aa3535d325b0d86d88c1a52740ee201959))
* **health:** keep recently played files available during automatic repair ([#1713](https://github.com/KyberDot/infinidysk-bk/issues/1713)) ([4bef51e](https://github.com/KyberDot/infinidysk-bk/commit/4bef51e7dca75fdb16ee1e174d20f07b0064aab3))
* **health:** PAR2 background repair is now off by default ([#1762](https://github.com/KyberDot/infinidysk-bk/issues/1762)) ([d8169d4](https://github.com/KyberDot/infinidysk-bk/commit/d8169d47771aa4b9e2720aa0d915dd385b7e2fa5))
* **health:** PAR2 repair no longer fails on multi-volume releases with an identity byte-limit error ([#1694](https://github.com/KyberDot/infinidysk-bk/issues/1694)) ([f5bc20b](https://github.com/KyberDot/infinidysk-bk/commit/f5bc20b93ac6f106bf3d4d7dcc1bd89e9e95883d))
* **health:** repairs follow the Arr's own search instead of always waiting two minutes ([#1867](https://github.com/KyberDot/infinidysk-bk/issues/1867)) ([9b6ae7a](https://github.com/KyberDot/infinidysk-bk/commit/9b6ae7a7758499d692d1181573784a83a5c40dec))
* **health:** repairs no longer replace a newer file the Arr imported from another download ([#1832](https://github.com/KyberDot/infinidysk-bk/issues/1832)) ([107cabe](https://github.com/KyberDot/infinidysk-bk/commit/107cabe2704dcb0ad23e703c4a36fc816ed64b57))
* **health:** replace releases that break during playback instead of keeping them as damaged ([#1631](https://github.com/KyberDot/infinidysk-bk/issues/1631)) ([e250e47](https://github.com/KyberDot/infinidysk-bk/commit/e250e478d3876486c52dafb93127e0387b3064fc))
* **health:** report PAR2 size refusals before discovery ([#2231](https://github.com/KyberDot/infinidysk-bk/issues/2231)) ([c97d99e](https://github.com/KyberDot/infinidysk-bk/commit/c97d99e09e7ae2e7d45654c0e918a6852746dc6c))
* **health:** search again when an accepted replacement fails while hidden ([#1927](https://github.com/KyberDot/infinidysk-bk/issues/1927)) ([b07e7a7](https://github.com/KyberDot/infinidysk-bk/commit/b07e7a79e0de802de92a4e93a776196fb58be4ad)), closes [#1926](https://github.com/KyberDot/infinidysk-bk/issues/1926)
* **health:** skip media analysis requests for deleted files ([#1916](https://github.com/KyberDot/infinidysk-bk/issues/1916)) ([a5b33db](https://github.com/KyberDot/infinidysk-bk/commit/a5b33db6fafd2c34d7f2eca1e9b531b6ce871faa))
* **health:** stop a backlog of new files from delaying repairs of broken files ([#1938](https://github.com/KyberDot/infinidysk-bk/issues/1938)) ([971099b](https://github.com/KyberDot/infinidysk-bk/commit/971099bc4a0a3f59bb7df883ba6e6dd5a1134add))
* **health:** stop PAR2 identity probing of dead volumes with untrusted ranges ([#1752](https://github.com/KyberDot/infinidysk-bk/issues/1752)) ([6000cd4](https://github.com/KyberDot/infinidysk-bk/commit/6000cd49edcd5e209567c3b4a559b746e9e0ddd6))
* **health:** treat null pending multipart parts as empty during PAR2 repair ([#1740](https://github.com/KyberDot/infinidysk-bk/issues/1740)) ([933b800](https://github.com/KyberDot/infinidysk-bk/commit/933b800c57b6749abe93c1d55087d874530acdd7))
* **import:** a hung library mount no longer stops Arrs from adding downloads ([#2029](https://github.com/KyberDot/infinidysk-bk/issues/2029)) ([e07e61f](https://github.com/KyberDot/infinidysk-bk/commit/e07e61fc97abaf38d5480c401092e5234ad233b4))
* **import:** checking the library no longer freezes the app ([#1934](https://github.com/KyberDot/infinidysk-bk/issues/1934)) ([3f69590](https://github.com/KyberDot/infinidysk-bk/commit/3f6959002ba7619fa2b9d1b4369de30b6f85cd6c))
* **import:** correct Decypharr migration readiness counts ([#2205](https://github.com/KyberDot/infinidysk-bk/issues/2205)) ([9a024fa](https://github.com/KyberDot/infinidysk-bk/commit/9a024fa112874b06489132921a562132d1bc4fa3))
* **import:** correct playback and seeking for Decypharr files with varying article sizes ([#2211](https://github.com/KyberDot/infinidysk-bk/issues/2211)) ([898251d](https://github.com/KyberDot/infinidysk-bk/commit/898251d4bfe5986e7b813ceca12b742f2150c193))
* **import:** installs upgraded from 1.x no longer lose library links to files the import skipped ([#2011](https://github.com/KyberDot/infinidysk-bk/issues/2011)) ([70764e4](https://github.com/KyberDot/infinidysk-bk/commit/70764e49765a99e15cd10c410f3449886e107428))
* **import:** measure a pending volume when a known size cannot fit its articles ([#1878](https://github.com/KyberDot/infinidysk-bk/issues/1878)) ([180f9ab](https://github.com/KyberDot/infinidysk-bk/commit/180f9abf1eddd581a6257da7a5e8ca021a19ea92))
* **import:** migrate large legacy metadata without size-based skips ([#1797](https://github.com/KyberDot/infinidysk-bk/issues/1797)) ([29f8e2f](https://github.com/KyberDot/infinidysk-bk/commit/29f8e2f4b9eb83f4cfc41fc739b1e853321a9534))
* **import:** migration no longer follows symlinks out of the old config folder ([#1796](https://github.com/KyberDot/infinidysk-bk/issues/1796)) ([a877923](https://github.com/KyberDot/infinidysk-bk/commit/a877923a8bb0cbaacf7f71662bd1f8bd4747c6bf))
* **import:** protect symlinks and STRM files when library conversion is interrupted ([#2219](https://github.com/KyberDot/infinidysk-bk/issues/2219)) ([c6a77cd](https://github.com/KyberDot/infinidysk-bk/commit/c6a77cdf9448baaf358c8ccd9e535bf7bb69cfc6))
* **import:** reassigning a file in Sonarr or Radarr no longer breaks its symlink ([#2125](https://github.com/KyberDot/infinidysk-bk/issues/2125)) ([9501845](https://github.com/KyberDot/infinidysk-bk/commit/9501845cacbc8a650853f50700077a64e727b9a5))
* **import:** reject Arr paths that climb out of a library folder ([#1800](https://github.com/KyberDot/infinidysk-bk/issues/1800)) ([fe058ed](https://github.com/KyberDot/infinidysk-bk/commit/fe058edfa5dcd20dc2b98ce2bce766d2ba54d053))
* **import:** restrict the handoff job backfill to completed C# imports ([#2229](https://github.com/KyberDot/infinidysk-bk/issues/2229)) ([de884a3](https://github.com/KyberDot/infinidysk-bk/commit/de884a3a6d19fb6b72db4aca08c164d45b87db52))
* **import:** STRM files carried over from 1.x are cleaned up with their download history ([#2004](https://github.com/KyberDot/infinidysk-bk/issues/2004)) ([968cc07](https://github.com/KyberDot/infinidysk-bk/commit/968cc07d8b1857caba408104dd221babaaf52c96))
* **import:** the dead link review no longer ends early or removes a link you did not confirm ([#2048](https://github.com/KyberDot/infinidysk-bk/issues/2048)) ([32c03a1](https://github.com/KyberDot/infinidysk-bk/commit/32c03a1faa9978744b476e45e617194d92c01a07))
* **import:** the import report shows progress instead of a silent console ([#1877](https://github.com/KyberDot/infinidysk-bk/issues/1877)) ([b29bc25](https://github.com/KyberDot/infinidysk-bk/commit/b29bc257bd0ecf55b025fc8027f74a4e41e963ea))
* **import:** upgrading from 1.x shows progress while it checks your library instead of looking stuck ([#1799](https://github.com/KyberDot/infinidysk-bk/issues/1799)) ([53bd352](https://github.com/KyberDot/infinidysk-bk/commit/53bd3524485eed2339fe61669eb0985066f356d0))
* **metrics:** keep remove-unread observation window across updates during WebDAV playback ([#2210](https://github.com/KyberDot/infinidysk-bk/issues/2210)) ([f5c56e3](https://github.com/KyberDot/infinidysk-bk/commit/f5c56e3b5b7abe87155c8c8cfdaccd3819716603))
* **mount:** a replacement container waits for the old one to stop instead of taking over its mount ([#1974](https://github.com/KyberDot/infinidysk-bk/issues/1974)) ([1ff32e8](https://github.com/KyberDot/infinidysk-bk/commit/1ff32e8c03f67c36c90fa562ee7ab46db62b473b))
* **mount:** distinguish failed tuning writes from external tuning ([#1866](https://github.com/KyberDot/infinidysk-bk/issues/1866)) ([3bee375](https://github.com/KyberDot/infinidysk-bk/commit/3bee3758d2602bc8a003b93298c453550c114883))
* **mount:** keep files referenced by legacy library links ([#1828](https://github.com/KyberDot/infinidysk-bk/issues/1828)) ([4e1c914](https://github.com/KyberDot/infinidysk-bk/commit/4e1c914b7ad927bbf205126199ff9955981ef2bc))
* **mount:** prevent corrupted partial articles from reaching buffered FUSE readers or staying in the page cache ([#2260](https://github.com/KyberDot/infinidysk-bk/issues/2260)) ([d131eb9](https://github.com/KyberDot/infinidysk-bk/commit/d131eb980602ab6a6411b5057b6fc41015617b4a))
* **mount:** prevent FUSE startup hangs and recover after busy shutdowns ([#2221](https://github.com/KyberDot/infinidysk-bk/issues/2221)) ([b918199](https://github.com/KyberDot/infinidysk-bk/commit/b918199517f1076701f6b0921a8f9db51b0c1adb))
* **mount:** the FUSE mount keeps serving after kernel errors and cleans up when it stops ([#1913](https://github.com/KyberDot/infinidysk-bk/issues/1913)) ([2d28588](https://github.com/KyberDot/infinidysk-bk/commit/2d2858837d778cd524c380cd2f8d964f4d9d8550))
* **mount:** the mount background request setting now applies in rootless containers and from the first read ([#2030](https://github.com/KyberDot/infinidysk-bk/issues/2030)) ([7559656](https://github.com/KyberDot/infinidysk-bk/commit/755965647366c4c05eeff14b5ae4b9ea4c06d51b))
* **mount:** update infinidysk-fuse to 0.13.0 and retry busy unmounts ([#2170](https://github.com/KyberDot/infinidysk-bk/issues/2170)) ([8638eee](https://github.com/KyberDot/infinidysk-bk/commit/8638eeeeff37d73e8c172546d984184b8489ce38)), closes [#2156](https://github.com/KyberDot/infinidysk-bk/issues/2156)
* **mount:** use infinidysk-fuse 0.11.0 for bounded unmount ([#1958](https://github.com/KyberDot/infinidysk-bk/issues/1958)) ([2d11474](https://github.com/KyberDot/infinidysk-bk/commit/2d11474b250ea184df7fd7f96d066322a093ac45))
* **mount:** warn about a private parent mount on Kubernetes and other containers ([#2027](https://github.com/KyberDot/infinidysk-bk/issues/2027)) ([e119eed](https://github.com/KyberDot/infinidysk-bk/commit/e119eed1837fb680ab5fd4755c26f3fde235b44e))
* **nntp:** a provider connection that falls out of step no longer serves the wrong article ([#2079](https://github.com/KyberDot/infinidysk-bk/issues/2079)) ([915425a](https://github.com/KyberDot/infinidysk-bk/commit/915425a0123b72cceb1fb24bc2e5d021e098d977))
* **nntp:** a provider that rejects the login pauses and retries on its own, with a retry button ([#2080](https://github.com/KyberDot/infinidysk-bk/issues/2080)) ([22f38a2](https://github.com/KyberDot/infinidysk-bk/commit/22f38a224acc5187e8348e975982bbbd65776a6f))
* **nntp:** a provider that serves another post's article under a segment's id is recognised as a wrong copy ([#1986](https://github.com/KyberDot/infinidysk-bk/issues/1986)) ([6f5d481](https://github.com/KyberDot/infinidysk-bk/commit/6f5d48151fe69b02b580e8fd1a7e185f4a08bd9c))
* **nntp:** brief connection failures no longer shrink the provider pool ([#1883](https://github.com/KyberDot/infinidysk-bk/issues/1883)) ([b77a82f](https://github.com/KyberDot/infinidysk-bk/commit/b77a82f78d189065ff6ef8cc638abf291e59723e))
* **nntp:** fail over faster when a provider stops answering ([#2132](https://github.com/KyberDot/infinidysk-bk/issues/2132)) ([5ab8127](https://github.com/KyberDot/infinidysk-bk/commit/5ab8127bc629eb2d3acc96b3fc7769dc93b40f89))
* **nntp:** fail over on articles that end before their announced size ([#1805](https://github.com/KyberDot/infinidysk-bk/issues/1805)) ([27ce044](https://github.com/KyberDot/infinidysk-bk/commit/27ce0448d4b6a27f4ffe990dadf2b195c29d72e5))
* **nntp:** hand a new connection's slot to its worker after unlocking ([#2264](https://github.com/KyberDot/infinidysk-bk/issues/2264)) ([ba50127](https://github.com/KyberDot/infinidysk-bk/commit/ba50127349d306b19414866ee3cf836b12a96388))
* **nntp:** hitting one provider's quota no longer stalls missing articles on other providers ([#2158](https://github.com/KyberDot/infinidysk-bk/issues/2158)) ([5d0f4ce](https://github.com/KyberDot/infinidysk-bk/commit/5d0f4cea05da7c8d89d1d26bfadb1dcc6be2e326))
* **nntp:** keep idle provider connections quiet and close them cleanly ([#1961](https://github.com/KyberDot/infinidysk-bk/issues/1961)) ([92545c9](https://github.com/KyberDot/infinidysk-bk/commit/92545c92fbfe89b96f389ecc818084becee45b2f))
* **nntp:** look up a provider's address once when opening many connections ([#1899](https://github.com/KyberDot/infinidysk-bk/issues/1899)) ([f71df83](https://github.com/KyberDot/infinidysk-bk/commit/f71df8362eb8481acee36d2598e769aeb0c3c1c2))
* **nntp:** playback and imports no longer stall when a provider refuses extra connections ([#1623](https://github.com/KyberDot/infinidysk-bk/issues/1623)) ([5b5260e](https://github.com/KyberDot/infinidysk-bk/commit/5b5260eb60ca8ac3385fbed865dcc8fe433ac4b9))
* **nntp:** report stalled provider connections accurately and bound login time ([#1887](https://github.com/KyberDot/infinidysk-bk/issues/1887)) ([d1bb0af](https://github.com/KyberDot/infinidysk-bk/commit/d1bb0afe99bf5a6d9f920e88ac2d8f4a23760e16))
* **nntp:** retry on a new connection when the server ends the session with 400 ([#1889](https://github.com/KyberDot/infinidysk-bk/issues/1889)) ([6874a08](https://github.com/KyberDot/infinidysk-bk/commit/6874a08c44adff6ec2a26e68f786f85366daf387))
* **nntp:** saving provider settings no longer exceeds connection limits or triggers 502 pauses ([#2261](https://github.com/KyberDot/infinidysk-bk/issues/2261)) ([c001c57](https://github.com/KyberDot/infinidysk-bk/commit/c001c57e08d8d4002c6568511569decee6f722ff))
* **nntp:** skip reconnect pacing when the caller cancels a read ([#1658](https://github.com/KyberDot/infinidysk-bk/issues/1658)) ([6f8a40c](https://github.com/KyberDot/infinidysk-bk/commit/6f8a40c6b654d02a23aa02b73c11b99935e6fb8a))
* **nntp:** stop stalled providers from repeatedly interrupting playback while keeping fallback available ([#2228](https://github.com/KyberDot/infinidysk-bk/issues/2228)) ([4eafe42](https://github.com/KyberDot/infinidysk-bk/commit/4eafe42f39271eb947263685f125ed4239fd1b2b))
* **nntp:** treat 481 "maximum connections per user" as a connection limit ([#1668](https://github.com/KyberDot/infinidysk-bk/issues/1668)) ([c50c2f9](https://github.com/KyberDot/infinidysk-bk/commit/c50c2f9644c7b81b1de3a1e1520e3d6b76216d1b))
* **nntp:** try another provider address when one does not answer ([#1891](https://github.com/KyberDot/infinidysk-bk/issues/1891)) ([4ab40fc](https://github.com/KyberDot/infinidysk-bk/commit/4ab40fcb495c9936bb2b3a3b1e05fefcbc243ce7))
* **nntp:** validate article offsets after the full part header arrives ([#1886](https://github.com/KyberDot/infinidysk-bk/issues/1886)) ([5ac1ab2](https://github.com/KyberDot/infinidysk-bk/commit/5ac1ab2b9c5556b441e7cc117722032016a7a3e2))
* **par2:** free repair space while keeping database rollback available ([#2232](https://github.com/KyberDot/infinidysk-bk/issues/2232)) ([318829c](https://github.com/KyberDot/infinidysk-bk/commit/318829c022cd91851387ee503bac45a3491a55f5))
* **par2:** index large PAR2 sets without quadratic lookups ([#1801](https://github.com/KyberDot/infinidysk-bk/issues/1801)) ([8c1fdff](https://github.com/KyberDot/infinidysk-bk/commit/8c1fdff880d8693bb1b4081580587aa209794f67))
* **par2:** keep repairs working when FUSE is unavailable ([#2208](https://github.com/KyberDot/infinidysk-bk/issues/2208)) ([aac3f59](https://github.com/KyberDot/infinidysk-bk/commit/aac3f59c5c2978e664d7df9d2e023cd57f84260e))
* **par2:** malformed PAR2 files can no longer cause quadratic CPU spikes ([#2174](https://github.com/KyberDot/infinidysk-bk/issues/2174)) ([73c18dc](https://github.com/KyberDot/infinidysk-bk/commit/73c18dc0865aa1534194906c66e73c80165c9cae))
* **par2:** read rollback patch IDs from SQLite table rows ([#2234](https://github.com/KyberDot/infinidysk-bk/issues/2234)) ([e21dee9](https://github.com/KyberDot/infinidysk-bk/commit/e21dee9c7c02b6399f7b47264ee0302f8fea4610))
* **par2:** stop a PAR2 repair that cannot succeed without reading the whole release ([#2246](https://github.com/KyberDot/infinidysk-bk/issues/2246)) ([92baa5c](https://github.com/KyberDot/infinidysk-bk/commit/92baa5c7eff8db0a760cc6f98d9628824ef3f3ff))
* **par2:** stop PAR2 discovery from running out of memory on releases with many recovery volumes ([#2201](https://github.com/KyberDot/infinidysk-bk/issues/2201)) ([1353687](https://github.com/KyberDot/infinidysk-bk/commit/13536870256d69699964503d832c608ca4911251))
* **par2:** stop PAR2 repair from running out of memory during reconstruction ([#2202](https://github.com/KyberDot/infinidysk-bk/issues/2202)) ([50fc0a1](https://github.com/KyberDot/infinidysk-bk/commit/50fc0a1da4dfd9619126c6615d76ffc0d278fb5e))
* **queue:** a waiting import continues as soon as its PAR2 repair ends ([#2245](https://github.com/KyberDot/infinidysk-bk/issues/2245)) ([b46f748](https://github.com/KyberDot/infinidysk-bk/commit/b46f74872fe9acec0fb867d698e7b49af9dae731))
* **queue:** an import stuck on hung provider requests is retried even with a small connection limit ([#2009](https://github.com/KyberDot/infinidysk-bk/issues/2009)) ([bfca460](https://github.com/KyberDot/infinidysk-bk/commit/bfca4607799ce5efde8d083159a743faecf4e402))
* **queue:** an NZB that lists the same article twice and lacks another no longer imports as complete ([#2093](https://github.com/KyberDot/infinidysk-bk/issues/2093)) ([217840d](https://github.com/KyberDot/infinidysk-bk/commit/217840d7f9418c481aa43478ecb58a32c4872ca6))
* **queue:** an NZB with a duplicate article listed early now imports ([#2025](https://github.com/KyberDot/infinidysk-bk/issues/2025)) ([a1c70f0](https://github.com/KyberDot/infinidysk-bk/commit/a1c70f05e26c094446000c2ecef7fc5a525b635d))
* **queue:** bound outstanding import tasks ([#1803](https://github.com/KyberDot/infinidysk-bk/issues/1803)) ([1155315](https://github.com/KyberDot/infinidysk-bk/commit/11553154af8a75c533527c85a6679078115a780c))
* **queue:** bzip2-compressed and UTF-16 NZBs now import instead of failing ([#2024](https://github.com/KyberDot/infinidysk-bk/issues/2024)) ([694c0e2](https://github.com/KyberDot/infinidysk-bk/commit/694c0e275bb8ba6e86b648f45d76645ff6cbff14))
* **queue:** deleting a job that is downloading stops it right away ([#2005](https://github.com/KyberDot/infinidysk-bk/issues/2005)) ([5df2810](https://github.com/KyberDot/infinidysk-bk/commit/5df2810b09e46b9c3889e9425decd3d01a8b5661))
* **queue:** do not record inconclusive article misses as missing evidence ([#1745](https://github.com/KyberDot/infinidysk-bk/issues/1745)) ([1db170a](https://github.com/KyberDot/infinidysk-bk/commit/1db170a7be78a620bb9877a433bb9eea2fcac5ef))
* **queue:** fail over when a provider returns another post's first segment ([87a6f87](https://github.com/KyberDot/infinidysk-bk/commit/87a6f87a37597fe88fb5f7c9cae81f7c03be2fa1))
* **queue:** filter all finished history entries with finished_after_ms ([#2254](https://github.com/KyberDot/infinidysk-bk/issues/2254)) ([6e363c1](https://github.com/KyberDot/infinidysk-bk/commit/6e363c12607c02406fa50d9e857af516445ffb78))
* **queue:** honor the service umask for completed STRM downloads ([#1975](https://github.com/KyberDot/infinidysk-bk/issues/1975)) ([d10771b](https://github.com/KyberDot/infinidysk-bk/commit/d10771b08e6b18542d2d840d4a84691c0f6b1457))
* **queue:** imported files keep their Usenet post date when Queue Pipelining is enabled ([#1637](https://github.com/KyberDot/infinidysk-bk/issues/1637)) ([036cbea](https://github.com/KyberDot/infinidysk-bk/commit/036cbeaeeb15aac187a60e6256be6bf447dd3d22))
* **queue:** indexer watermark files no longer fail imports with 'Rar signature not found' on some providers ([#1679](https://github.com/KyberDot/infinidysk-bk/issues/1679)) ([e1130a0](https://github.com/KyberDot/infinidysk-bk/commit/e1130a0129fa4ffb479a0fa226b696cc575706fe))
* **queue:** keep misnamed or obfuscated PAR2 files out of the library ([#2227](https://github.com/KyberDot/infinidysk-bk/issues/2227)) ([ae98092](https://github.com/KyberDot/infinidysk-bk/commit/ae980921fec773b8e058c7fab0fecb2d8dd7b4ac))
* **queue:** limit concurrent archive key derivations ([#1804](https://github.com/KyberDot/infinidysk-bk/issues/1804)) ([6073369](https://github.com/KyberDot/infinidysk-bk/commit/607336974219104987752825e99fd17ba9c6ae4a))
* **queue:** long filenames that truncate to Windows reserved names are prefixed safely ([#2172](https://github.com/KyberDot/infinidysk-bk/issues/2172)) ([a8cfeb8](https://github.com/KyberDot/infinidysk-bk/commit/a8cfeb89d22dc4450a60d63ed86a49fc221173f7))
* **queue:** preserve first-volume header ordering for stored RAR files ([#1688](https://github.com/KyberDot/infinidysk-bk/issues/1688)) ([206b9ad](https://github.com/KyberDot/infinidysk-bk/commit/206b9ad7e0f48c3a9147a3c88def368d23298919))
* **queue:** preserve playback for NZBs with omitted interior parts ([#1594](https://github.com/KyberDot/infinidysk-bk/issues/1594)) ([b3396fe](https://github.com/KyberDot/infinidysk-bk/commit/b3396fe8ca57a0023cf9275638c77b91bc0e338b))
* **queue:** RAR sets whose file name changes after the first volume now import instead of failing with "RAR volumes are missing" ([#2084](https://github.com/KyberDot/infinidysk-bk/issues/2084)) ([7423799](https://github.com/KyberDot/infinidysk-bk/commit/7423799f4f448bd5fab8976d4c742eef5d663e39))
* **queue:** skip unavailable optional first-segment metadata ([#1625](https://github.com/KyberDot/infinidysk-bk/issues/1625)) ([b9604a2](https://github.com/KyberDot/infinidysk-bk/commit/b9604a2321d71266a1d641d322fc8c78dcdd325c))
* **queue:** STRM and library files are no longer written through symlinked subfolders ([#1798](https://github.com/KyberDot/infinidysk-bk/issues/1798)) ([b030f90](https://github.com/KyberDot/infinidysk-bk/commit/b030f9001a1bccd85ad223533ee7c6cd10753117))
* **queue:** STRM cleanup and writes no longer follow planted paths out of the STRM folder ([#1793](https://github.com/KyberDot/infinidysk-bk/issues/1793)) ([ce0868e](https://github.com/KyberDot/infinidysk-bk/commit/ce0868e4175c58dba3a9611d462847938482324d))
* remove unlinked files no longer deletes a file after one run that could not see its link ([#2015](https://github.com/KyberDot/infinidysk-bk/issues/2015)) ([f6caee4](https://github.com/KyberDot/infinidysk-bk/commit/f6caee4cb8e1df87d2402141584c3693ff984504))
* remove unlinked files waits for review when part of the library looks out of view ([#2016](https://github.com/KyberDot/infinidysk-bk/issues/2016)) ([f0ff5ca](https://github.com/KyberDot/infinidysk-bk/commit/f0ff5cadcfe855a383a469ec725e99460a65de15))
* retry a busy daily maintenance slot in place instead of skipping to tomorrow ([#1747](https://github.com/KyberDot/infinidysk-bk/issues/1747)) ([d46bf6e](https://github.com/KyberDot/infinidysk-bk/commit/d46bf6ee74b45e90a6d5d50d1686294083a5685f))
* **sab:** jobs added by URL take the indexer's NZB name instead of a time-based name ([#2028](https://github.com/KyberDot/infinidysk-bk/issues/2028)) ([d8a24e3](https://github.com/KyberDot/infinidysk-bk/commit/d8a24e338f3c40e1b42cfce2c0cd796f78bdb3ac))
* **sab:** support nested playback files and unread cleanup in shared categories ([#2094](https://github.com/KyberDot/infinidysk-bk/issues/2094)) ([4022baf](https://github.com/KyberDot/infinidysk-bk/commit/4022baf670e09235170dda0b483fc3fb985c53bb))
* scheduled orphan cleanup and database backups no longer skip nights ([#1738](https://github.com/KyberDot/infinidysk-bk/issues/1738)) ([ce51abc](https://github.com/KyberDot/infinidysk-bk/commit/ce51abc223622c53d3e4c62623e12283b4035c6e))
* **sharpcompress:** truncate RAR passwords to 127 characters before key derivation ([#1751](https://github.com/KyberDot/infinidysk-bk/issues/1751)) ([db347c7](https://github.com/KyberDot/infinidysk-bk/commit/db347c75c4a32d4d029f2dfcd8839e83a8f47eff))
* **stream:** a segment no longer plays as another post's article when another provider has the right one ([#1987](https://github.com/KyberDot/infinidysk-bk/issues/1987)) ([e733756](https://github.com/KyberDot/infinidysk-bk/commit/e7337567d1607992c39710e342ea4e88ca8fe034))
* **stream:** a wrong article kept in the segment cache is no longer played in place of the right one ([#1988](https://github.com/KyberDot/infinidysk-bk/issues/1988)) ([5ce29fc](https://github.com/KyberDot/infinidysk-bk/commit/5ce29fc6554edc30ba21e230f81b74ced1dd666d))
* **stream:** fetch a segment again when its read-ahead failed before the reader needed it ([#1888](https://github.com/KyberDot/infinidysk-bk/issues/1888)) ([159efcb](https://github.com/KyberDot/infinidysk-bk/commit/159efcbb1768f0d50e4b06d8e92271314ade8459))
* **stream:** playback no longer joins two providers' copies of a segment when the first one fails partway ([#1989](https://github.com/KyberDot/infinidysk-bk/issues/1989)) ([311f5d4](https://github.com/KyberDot/infinidysk-bk/commit/311f5d48dd049931c58fe33dcbb3c2533f2d74a6)), closes [#1915](https://github.com/KyberDot/infinidysk-bk/issues/1915)
* **stream:** prefer ready peers on other backbones for playback hedges ([#2214](https://github.com/KyberDot/infinidysk-bk/issues/2214)) ([53c424d](https://github.com/KyberDot/infinidysk-bk/commit/53c424d0dbb5d0939378bd18211707aa32787332))
* **stream:** recover quickly when a provider goes silent mid-article ([#2140](https://github.com/KyberDot/infinidysk-bk/issues/2140)) ([57ada31](https://github.com/KyberDot/infinidysk-bk/commit/57ada318415bedb5b5fe078680546ad91bbf6197))
* **stream:** reuse metadata scan data for library scans and playback ([#1914](https://github.com/KyberDot/infinidysk-bk/issues/1914)) ([a248440](https://github.com/KyberDot/infinidysk-bk/commit/a248440504a84c6d4a8dea2daff074b17320b1fa))
* **stream:** seeks and new streams no longer wait behind another stream's read-ahead ([#2138](https://github.com/KyberDot/infinidysk-bk/issues/2138)) ([d0a19e7](https://github.com/KyberDot/infinidysk-bk/commit/d0a19e7a83c4ffa9f837e554e230860c5c56a6de))
* **stream:** turning off the memory cache always empties it ([#1906](https://github.com/KyberDot/infinidysk-bk/issues/1906)) ([419024b](https://github.com/KyberDot/infinidysk-bk/commit/419024bc6b9817301c31bbb4cc044d48374dd5ad))
* **stream:** validate article placement using decoded length ([#2057](https://github.com/KyberDot/infinidysk-bk/issues/2057)) ([6112597](https://github.com/KyberDot/infinidysk-bk/commit/611259783ea8e4e35b4e490c1d22b27869d0cea2))
* **ui:** add German text for the Explorer file counts and the language error ([#2114](https://github.com/KyberDot/infinidysk-bk/issues/2114)) ([db34a3c](https://github.com/KyberDot/infinidysk-bk/commit/db34a3c37ff18087d0bfbfd30c0a1837c389a524)), closes [#2049](https://github.com/KyberDot/infinidysk-bk/issues/2049)
* **ui:** amber warning icons, phone layouts, file details in a side sheet and clearer login errors ([#2081](https://github.com/KyberDot/infinidysk-bk/issues/2081)) ([199fc0d](https://github.com/KyberDot/infinidysk-bk/commit/199fc0d10235c1833b5e78e268e22f20e62cd482))
* **ui:** cleanup shows how many empty folders it removed, and cancel stops it ([#1884](https://github.com/KyberDot/infinidysk-bk/issues/1884)) ([6c0f572](https://github.com/KyberDot/infinidysk-bk/commit/6c0f572741163456d5533819e4e8babe87b98fa2))
* **ui:** clearer status and failure reasons on phones, and a missing-articles rate that reflects playback ([#1874](https://github.com/KyberDot/infinidysk-bk/issues/1874)) ([6b6dcad](https://github.com/KyberDot/infinidysk-bk/commit/6b6dcad9092a08f0a3792e879fd27e6737fd9b7d))
* **ui:** counts of 1,000 and more show digit grouping on every page ([#2101](https://github.com/KyberDot/infinidysk-bk/issues/2101)) ([7a93a77](https://github.com/KyberDot/infinidysk-bk/commit/7a93a778d8cf5b7cea899390848be8f39d9dc1d3))
* **ui:** German wording review ([#2121](https://github.com/KyberDot/infinidysk-bk/issues/2121)) ([9ee0cfa](https://github.com/KyberDot/infinidysk-bk/commit/9ee0cfaf358f176064086ba83bc524a3e62132e7))
* **ui:** keep Explorer file details readable on narrow screens ([#2013](https://github.com/KyberDot/infinidysk-bk/issues/2013)) ([15e4066](https://github.com/KyberDot/infinidysk-bk/commit/15e4066b02b2f6943f3f0499d4c5d73ca129b5a6))
* **ui:** keyboard focus, phone layouts and light-theme controls work across the admin UI ([#2266](https://github.com/KyberDot/infinidysk-bk/issues/2266)) ([b7f58fb](https://github.com/KyberDot/infinidysk-bk/commit/b7f58fb3fddce175dc3c6ba777cd7d5ae4fd28d6))
* **ui:** live data keeps updating behind nginx-style reverse proxies ([#1965](https://github.com/KyberDot/infinidysk-bk/issues/1965)) ([67b02a6](https://github.com/KyberDot/infinidysk-bk/commit/67b02a6ee3c71d6b9ec9bf0f1f4b2902427846ed))
* **ui:** memory overview no longer counts reclaimable kernel cache as app memory ([#1813](https://github.com/KyberDot/infinidysk-bk/issues/1813)) ([d4f5daf](https://github.com/KyberDot/infinidysk-bk/commit/d4f5daf5991447d2726a5b22d9232c5d9c265c94))
* **ui:** open tabs no longer flood the server with refreshes during large cleanups ([#1850](https://github.com/KyberDot/infinidysk-bk/issues/1850)) ([ae1b19c](https://github.com/KyberDot/infinidysk-bk/commit/ae1b19ca39a4d3abddc81484a7fadd74177393c5))
* **ui:** pick the folder plural on its own in Explorer counts ([#2110](https://github.com/KyberDot/infinidysk-bk/issues/2110)) ([111bc5f](https://github.com/KyberDot/infinidysk-bk/commit/111bc5fd5ba49192953051b386effea69da8d85d)), closes [#2049](https://github.com/KyberDot/infinidysk-bk/issues/2049)
* **ui:** provider outages show for their full length in every window, including All time ([#1885](https://github.com/KyberDot/infinidysk-bk/issues/1885)) ([ba9fb1a](https://github.com/KyberDot/infinidysk-bk/commit/ba9fb1a2204c7d26c492447a41826ffa49d9540e))
* **ui:** provider speed tests report the full speed the provider delivered ([#2063](https://github.com/KyberDot/infinidysk-bk/issues/2063)) ([466c477](https://github.com/KyberDot/infinidysk-bk/commit/466c4770953ff327ac84cd0153a20696ced8e209))
* **ui:** reserve scrollbar gutter in media preview to stop resize loop ([#1672](https://github.com/KyberDot/infinidysk-bk/issues/1672)) ([ec9f606](https://github.com/KyberDot/infinidysk-bk/commit/ec9f606a05be873d7218539fb9b31a09b08fc971))
* **ui:** say which downloads a confirmed unread cleanup dry run removes ([#2116](https://github.com/KyberDot/infinidysk-bk/issues/2116)) ([e21e684](https://github.com/KyberDot/infinidysk-bk/commit/e21e68487cc49461c878d546647b8bf9f73a1c6a))
* **ui:** season packs no longer repeat the same Arr import message per episode ([#1811](https://github.com/KyberDot/infinidysk-bk/issues/1811)) ([c141857](https://github.com/KyberDot/infinidysk-bk/commit/c1418571699a19c0ac9c60c2b60ba3353aa24c25))
* **ui:** stalls on the overview count only pauses a viewer would notice ([#1830](https://github.com/KyberDot/infinidysk-bk/issues/1830)) ([317497d](https://github.com/KyberDot/infinidysk-bk/commit/317497d5cc93c013315f95b24172db5f271533e5))
* **ui:** summarize Arr queue issues per Arr on the queue page ([#1943](https://github.com/KyberDot/infinidysk-bk/issues/1943)) ([ff8937b](https://github.com/KyberDot/infinidysk-bk/commit/ff8937b7fcf2e9e5b5fd746b182d08b1a117ecb0)), closes [#1928](https://github.com/KyberDot/infinidysk-bk/issues/1928)
* **ui:** the Health page shows how many files need action, pages through all of them and updates as files change ([#2095](https://github.com/KyberDot/infinidysk-bk/issues/2095)) ([ad1cbe0](https://github.com/KyberDot/infinidysk-bk/commit/ad1cbe01ed404b275a5a6c11cedbfbfef7a1b1c2))
* **ui:** the Queue fits phone screens, and the theme and language menu is easier to find ([#2117](https://github.com/KyberDot/infinidysk-bk/issues/2117)) ([5dfec5c](https://github.com/KyberDot/infinidysk-bk/commit/5dfec5c1f1f23f9c96ec880bc97d406defa4de91))
* **usenet:** backup accounts in a storage group are no longer charged for an article already rejected from that group ([#1724](https://github.com/KyberDot/infinidysk-bk/issues/1724)) ([a72e11d](https://github.com/KyberDot/infinidysk-bk/commit/a72e11d7c74edef3e69e019ff3fc7f66c99f8c78))
* **usenet:** classify corrupt decoded bodies as health-neutral discards ([#1678](https://github.com/KyberDot/infinidysk-bk/issues/1678)) ([ffca62a](https://github.com/KyberDot/infinidysk-bk/commit/ffca62ae745762fb926ba3da350b3d154818b57b))
* **usenet:** distinguish connection-open failures from local admission waits ([#1619](https://github.com/KyberDot/infinidysk-bk/issues/1619)) ([7f46bc3](https://github.com/KyberDot/infinidysk-bk/commit/7f46bc3fc11e066676caaaa54b5e41490416b1d3))
* **usenet:** keep backup-only providers demand-only with no warm floor ([#1687](https://github.com/KyberDot/infinidysk-bk/issues/1687)) ([41a1475](https://github.com/KyberDot/infinidysk-bk/commit/41a1475f0784b138b76e508939233e552c875d7c))
* **usenet:** playback no longer stalls when read-ahead fallbacks hold every failover slot ([#1657](https://github.com/KyberDot/infinidysk-bk/issues/1657)) ([279ead3](https://github.com/KyberDot/infinidysk-bk/commit/279ead31f991d1addc45b763cfc0d70fbb5b997c))
* **usenet:** share DATE liveness validation for probes and keepalives ([#1665](https://github.com/KyberDot/infinidysk-bk/issues/1665)) ([1a5276a](https://github.com/KyberDot/infinidysk-bk/commit/1a5276aa5752980f118181919f4032f24a4543a5))
* **usenet:** unregister completed bandwidth waiters without blocking the limiter lock ([#1711](https://github.com/KyberDot/infinidysk-bk/issues/1711)) ([18e902c](https://github.com/KyberDot/infinidysk-bk/commit/18e902c344a13d8d4db70c63b01f3f6edc618e78))
* **usenet:** warn with the reason when a segment fetch is classified as protocol ([#1746](https://github.com/KyberDot/infinidysk-bk/issues/1746)) ([9a14f4d](https://github.com/KyberDot/infinidysk-bk/commit/9a14f4dae4589e15c60d50ebb57dc4c7d66be03c))
* **webdav:** a paused or stuck player no longer keeps its read open forever ([#1993](https://github.com/KyberDot/infinidysk-bk/issues/1993)) ([98227d8](https://github.com/KyberDot/infinidysk-bk/commit/98227d8bb3e80b3f218eb841e0ce4b9e768e80f7))
* **webdav:** a restart no longer loses the count of STRM files still using the 1.x link form ([#2006](https://github.com/KyberDot/infinidysk-bk/issues/2006)) ([5cfaf14](https://github.com/KyberDot/infinidysk-bk/commit/5cfaf14df157e3d275a9ff1cb32939967478a50c))
* **webdav:** bound view response copies and handle length overruns ([#1592](https://github.com/KyberDot/infinidysk-bk/issues/1592)) ([d79c480](https://github.com/KyberDot/infinidysk-bk/commit/d79c480e6f165df1a81b8ae77121c59464bc1ff4))
* **webdav:** completed downloads no longer reappear right after an Arr import deletes them ([#1821](https://github.com/KyberDot/infinidysk-bk/issues/1821)) ([41fb2f0](https://github.com/KyberDot/infinidysk-bk/commit/41fb2f0d1878b80a2197dafe332e0d7a11a4bdf4))
* **webdav:** links an Arr deleted from completed downloads no longer come back during a long import ([#2008](https://github.com/KyberDot/infinidysk-bk/issues/2008)) ([12d00e0](https://github.com/KyberDot/infinidysk-bk/commit/12d00e040045482c3f7c13d09e0af2dd52f082b2))
* **webdav:** log why a stream was cut short ([#1892](https://github.com/KyberDot/infinidysk-bk/issues/1892)) ([78ed0b7](https://github.com/KyberDot/infinidysk-bk/commit/78ed0b7c81dcdb8f42d7ba2d87648f8fa8dc3314))
* **webdav:** open full read-ahead window after the first segment is read ([#1653](https://github.com/KyberDot/infinidysk-bk/issues/1653)) ([f830550](https://github.com/KyberDot/infinidysk-bk/commit/f83055055b1504ecc68ade5be0f7af1ab0da969a))
* **webdav:** re-reading a range with filled holes no longer aborts or returns 404 ([#1698](https://github.com/KyberDot/infinidysk-bk/issues/1698)) ([fa96956](https://github.com/KyberDot/infinidysk-bk/commit/fa969560b350dd1599737e80521aab88aa462d64))
* **webdav:** recognize strm links under the configured base url path prefix ([#1692](https://github.com/KyberDot/infinidysk-bk/issues/1692)) ([48715c5](https://github.com/KyberDot/infinidysk-bk/commit/48715c5157b3902db9e00aa37a4ebb8a15cc7887))
* **webdav:** seeking near the end of some files no longer fails ([#1656](https://github.com/KyberDot/infinidysk-bk/issues/1656)) ([4cdc4a0](https://github.com/KyberDot/infinidysk-bk/commit/4cdc4a02553a97c3771b438a7c3c8ec08f7478c0))


### Performance Improvements

* **api:** resolve filtered tree directories with one descendant scan ([#1671](https://github.com/KyberDot/infinidysk-bk/issues/1671)) ([9838c46](https://github.com/KyberDot/infinidysk-bk/commit/9838c462f0ce8e895757d2d7ab49728002029c99))
* **db:** index the health summary count ([#1851](https://github.com/KyberDot/infinidysk-bk/issues/1851)) ([ca5c4d0](https://github.com/KyberDot/infinidysk-bk/commit/ca5c4d03437eb343890301a542ec8d17d3932675))
* **health:** probe segments without cloning the file's list ([#1908](https://github.com/KyberDot/infinidysk-bk/issues/1908)) ([72b2118](https://github.com/KyberDot/infinidysk-bk/commit/72b211860c8f76ba4886d22f191c44b83fdbc46e))
* **import:** speed up article checks on large provider pools ([#2215](https://github.com/KyberDot/infinidysk-bk/issues/2215)) ([c4034cd](https://github.com/KyberDot/infinidysk-bk/commit/c4034cd6f8d336a4d739c9e542302fd6c113cff9))
* **nntp:** keep playback smooth when one provider connection stalls or hangs ([#2137](https://github.com/KyberDot/infinidysk-bk/issues/2137)) ([6a61164](https://github.com/KyberDot/infinidysk-bk/commit/6a611643bb15ef32527e612bf5e17426f91a8e60))
* **nntp:** reduce TLS download CPU and speed up first-chunk reads ([#2136](https://github.com/KyberDot/infinidysk-bk/issues/2136)) ([f051789](https://github.com/KyberDot/infinidysk-bk/commit/f051789b20561458e679670fae73803ab5627b91))
* **queue:** borrow segment IDs during import checks ([#2058](https://github.com/KyberDot/infinidysk-bk/issues/2058)) ([462b0d0](https://github.com/KyberDot/infinidysk-bk/commit/462b0d02ac32828264b90ee27d6644ff5fa88703))
* **queue:** faster seeking and smoother playback in multi-volume RAR releases ([#1636](https://github.com/KyberDot/infinidysk-bk/issues/1636)) ([40595d9](https://github.com/KyberDot/infinidysk-bk/commit/40595d9b28162922f4e49f7f42598b5453b3ac1b))
* **queue:** importing a release split into many RAR volumes needs less memory ([#2061](https://github.com/KyberDot/infinidysk-bk/issues/2061)) ([7c6c5d7](https://github.com/KyberDot/infinidysk-bk/commit/7c6c5d711a23eb4488c73ae4e6a27a89197894cc))
* **queue:** imports into large categories no longer read every existing folder ([#1856](https://github.com/KyberDot/infinidysk-bk/issues/1856)) ([3402409](https://github.com/KyberDot/infinidysk-bk/commit/340240947b71cd7f5c99e8fb5fd66dfa8c1b4e88))
* **queue:** imports with queue pipelining enabled no longer download archive headers twice ([#1622](https://github.com/KyberDot/infinidysk-bk/issues/1622)) ([b0df768](https://github.com/KyberDot/infinidysk-bk/commit/b0df768bc6e173d7d8e7cd953bde59dd093eb537))
* **queue:** RAR releases stream faster after the first volume ([#1634](https://github.com/KyberDot/infinidysk-bk/issues/1634)) ([85de0cf](https://github.com/KyberDot/infinidysk-bk/commit/85de0cfeef600669ee7920b4b453e5289ba8bbc0))
* **queue:** take an uploaded NZB without copying it ([#1910](https://github.com/KyberDot/infinidysk-bk/issues/1910)) ([1ebecc8](https://github.com/KyberDot/infinidysk-bk/commit/1ebecc81ec59b44c2e1d3a311cf54ba3ddb3c66e))
* **queue:** use less memory while an NZB with many files imports ([#1907](https://github.com/KyberDot/infinidysk-bk/issues/1907)) ([8833c5d](https://github.com/KyberDot/infinidysk-bk/commit/8833c5dbbb7810b84d38fec349402e71c569dddc))
* reduce idle memory retention and warn when memory limits are too tight ([#2165](https://github.com/KyberDot/infinidysk-bk/issues/2165)) ([c2b4b93](https://github.com/KyberDot/infinidysk-bk/commit/c2b4b936b1e0635d0b9c02a85d8f5d12f9a5a1fe))
* **stream:** let users release unused Linux memory after playback ([#1957](https://github.com/KyberDot/infinidysk-bk/issues/1957)) ([c28389d](https://github.com/KyberDot/infinidysk-bk/commit/c28389d1ff0b14817d376963f4ac43af957870a7))
* **stream:** reading a segment that is still downloading uses less CPU ([#2043](https://github.com/KyberDot/infinidysk-bk/issues/2043)) ([b91be24](https://github.com/KyberDot/infinidysk-bk/commit/b91be24a57b0c1311f86c356ef44bd3cee934b9e))
* **stream:** recover playback startup latency and lower CPU usage on real Usenet providers ([#2163](https://github.com/KyberDot/infinidysk-bk/issues/2163)) ([507c356](https://github.com/KyberDot/infinidysk-bk/commit/507c356459349fb026b35ba6b09e5c83d3923dd7))
* **stream:** reduce playback stalls when a read-ahead download goes silent ([#2218](https://github.com/KyberDot/infinidysk-bk/issues/2218)) ([12391f3](https://github.com/KyberDot/infinidysk-bk/commit/12391f3e5ea870dbed4d2ea56cfaf0470b4fee91))
* **stream:** rescue stalled playback faster without wasting duplicate downloads on slow providers ([#2139](https://github.com/KyberDot/infinidysk-bk/issues/2139)) ([eaa3ca0](https://github.com/KyberDot/infinidysk-bk/commit/eaa3ca05ca8963b69644d77ab77c2c658e02086b))
* **stream:** skip the progress channel of strict reads ([#1909](https://github.com/KyberDot/infinidysk-bk/issues/1909)) ([73258be](https://github.com/KyberDot/infinidysk-bk/commit/73258beec3360e96d76ba476f73d2a68524ffbd2))
* **stream:** speed up playback seeks and startup under prefetch load ([#2141](https://github.com/KyberDot/infinidysk-bk/issues/2141)) ([6d873df](https://github.com/KyberDot/infinidysk-bk/commit/6d873dfbfffa7bb703aff3c77dbd2a90b43bf218))
* **usenet:** multi-volume imports no longer stall on throttled reconnects ([#1621](https://github.com/KyberDot/infinidysk-bk/issues/1621)) ([b010c99](https://github.com/KyberDot/infinidysk-bk/commit/b010c990cffb47689823f8ab4f17f4648e946f4e))
* **webdav:** disable thread-pool unfair semaphore spinning to cut streaming CPU ([#1614](https://github.com/KyberDot/infinidysk-bk/issues/1614)) ([e406258](https://github.com/KyberDot/infinidysk-bk/commit/e40625863ba81f6324f82bc36876d78e6187279d))
* **webdav:** faster streaming when segments do not line up with response chunks ([#1893](https://github.com/KyberDot/infinidysk-bk/issues/1893)) ([c1f2b40](https://github.com/KyberDot/infinidysk-bk/commit/c1f2b40d2ac4e2f7f3e1f1370221428c1573aacb))
* **webdav:** fetch the rest of a seek range while the first article downloads ([#1697](https://github.com/KyberDot/infinidysk-bk/issues/1697)) ([2f9f45a](https://github.com/KyberDot/infinidysk-bk/commit/2f9f45a04d231f1ef931a835d6a189c4cf2b65f1)), closes [#1677](https://github.com/KyberDot/infinidysk-bk/issues/1677)
* **webdav:** memory returns to idle after playback stops ([#1617](https://github.com/KyberDot/infinidysk-bk/issues/1617)) ([37fba57](https://github.com/KyberDot/infinidysk-bk/commit/37fba5713a13d890b655d91006ad1c8f70dd31a9))
* **webdav:** new streams and seeks use less memory while ramping up ([#1618](https://github.com/KyberDot/infinidysk-bk/issues/1618)) ([f399e97](https://github.com/KyberDot/infinidysk-bk/commit/f399e9713ba9a661b15ccc09d741e83023872185))
* **webdav:** PAR2-verified files now stream at full speed ([#1664](https://github.com/KyberDot/infinidysk-bk/issues/1664)) ([4d5fc59](https://github.com/KyberDot/infinidysk-bk/commit/4d5fc595b6d62c114ee03eae3f8be6523272a085))
* **webdav:** pause prefetch when shared streams have no readers ([#1675](https://github.com/KyberDot/infinidysk-bk/issues/1675)) ([b73f56a](https://github.com/KyberDot/infinidysk-bk/commit/b73f56a7adc4228169b8d5a4443b7baa52f29c51))
* **webdav:** playback keeps moving when one article is slow to arrive ([#1660](https://github.com/KyberDot/infinidysk-bk/issues/1660)) ([4bbffc2](https://github.com/KyberDot/infinidysk-bk/commit/4bbffc23817e456de24e1b52c4585bc0a3e6e875))
* **webdav:** reduce CPU usage when streaming archives and encrypted files ([#2135](https://github.com/KyberDot/infinidysk-bk/issues/2135)) ([a6bd6a0](https://github.com/KyberDot/infinidysk-bk/commit/a6bd6a0e326d74ec2d9ae2b4423de686eb871b24))
* **webdav:** releases with very large articles start playing faster and use less memory ([#1635](https://github.com/KyberDot/infinidysk-bk/issues/1635)) ([c7d0da7](https://github.com/KyberDot/infinidysk-bk/commit/c7d0da7869ef846b18e93268848e70d3c6d11816))
* **webdav:** seeks and playback starts no longer wait on one slow first article ([#1670](https://github.com/KyberDot/infinidysk-bk/issues/1670)) ([54934ff](https://github.com/KyberDot/infinidysk-bk/commit/54934ffb7a73e9eef4fbb59877ce4aa963202218))
* **webdav:** smoother playback across multi-volume archive boundaries ([#1659](https://github.com/KyberDot/infinidysk-bk/issues/1659)) ([f9db281](https://github.com/KyberDot/infinidysk-bk/commit/f9db281a4bc57f53baf1578bb0df2e12bdb0754a))
* **webdav:** smoother playback across RAR volume boundaries ([#1630](https://github.com/KyberDot/infinidysk-bk/issues/1630)) ([13b1bee](https://github.com/KyberDot/infinidysk-bk/commit/13b1bee823d8fd5e745dcf09903edf769cbb315e))
* **webdav:** smoother playback with far shorter stalls between Usenet articles ([#1638](https://github.com/KyberDot/infinidysk-bk/issues/1638)) ([6260e1d](https://github.com/KyberDot/infinidysk-bk/commit/6260e1dda5b7418fa47a5517c9824c7728cf615b))
* **webdav:** smoother playback with fewer stalls while streaming ([#1606](https://github.com/KyberDot/infinidysk-bk/issues/1606)) ([31c837f](https://github.com/KyberDot/infinidysk-bk/commit/31c837fa08c04495de2a2201813199b5dce0326e))


### Reverts

* **webdav:** stream response bytes through the 256 KiB buffer again ([#1895](https://github.com/KyberDot/infinidysk-bk/issues/1895)) ([2aef6a6](https://github.com/KyberDot/infinidysk-bk/commit/2aef6a6bbc590963dc4ece3b45b9c5acc1fb328f))


### Build System

* 2.0.0 is the first stable 2.x release, with latest and 2 image tags ([#2000](https://github.com/KyberDot/infinidysk-bk/issues/2000)) ([9c78d88](https://github.com/KyberDot/infinidysk-bk/commit/9c78d88e2aef085daa8a8a67fabdcef04f9f84ee))
* **docker:** publish a nightly infinidysk-next image from main ([#1967](https://github.com/KyberDot/infinidysk-bk/issues/1967)) ([29468de](https://github.com/KyberDot/infinidysk-bk/commit/29468de7f1bedeb09b41bb116e8ec85232a91a80))
* **docker:** publish an official Helm chart for Kubernetes installs ([#1972](https://github.com/KyberDot/infinidysk-bk/issues/1972)) ([0e4eca2](https://github.com/KyberDot/infinidysk-bk/commit/0e4eca2392b86d8e02774581839e047bfe0075bf))
* publish 2.x images from infinidysk/infinidysk ([c773c9f](https://github.com/KyberDot/infinidysk-bk/commit/c773c9fbfe3f30bc25882a093a30e0149aa6b736))
* publish Linux binary archives with each release ([#1859](https://github.com/KyberDot/infinidysk-bk/issues/1859)) ([cdedc4b](https://github.com/KyberDot/infinidysk-bk/commit/cdedc4b4deb7fef5abed4b15c907cddda8870759))
* **yenc:** build from source without a git submodule or CMake ([#1973](https://github.com/KyberDot/infinidysk-bk/issues/1973)) ([b200d65](https://github.com/KyberDot/infinidysk-bk/commit/b200d6585cf6e79cc00bd7e5ba8f837d63a7bdf7))
* **yenc:** replace rapidyenc with simd-yenc and remove CMake ([#1976](https://github.com/KyberDot/infinidysk-bk/issues/1976)) ([d3c1035](https://github.com/KyberDot/infinidysk-bk/commit/d3c10356b333e8b24cda7dec44220ef2020ac2e2))

## [2.3.0](https://github.com/infinidysk/infinidysk/compare/v2.2.0...v2.3.0) (2026-12-16)


### Features

* **db:** let admins delete the saved SQLite copy after switching to PostgreSQL ([#2233](https://github.com/infinidysk/infinidysk/issues/2233)) ([e95433a](https://github.com/infinidysk/infinidysk/commit/e95433adf08b154702c78e8bcea4aa5f3b5dc556))
* **import:** keep signed Decypharr STRM links playing during migration ([#2222](https://github.com/infinidysk/infinidysk/issues/2222)) ([311e614](https://github.com/infinidysk/infinidysk/commit/311e614db0b408f7a6bb296d5395cabc7d82db09))
* **import:** migrate Decypharr Usenet libraries and symlinks ([#2213](https://github.com/infinidysk/infinidysk/issues/2213)) ([b08a197](https://github.com/infinidysk/infinidysk/commit/b08a1979d498fdd770d72ec223e673a9e2e6d6b5))
* **import:** report what a Decypharr library can migrate to infinidysk ([#2203](https://github.com/infinidysk/infinidysk/issues/2203)) ([d2dcbc0](https://github.com/infinidysk/infinidysk/commit/d2dcbc0ad1dc1622ccd79e19618625663e733306))
* **import:** verify playback and seeking for Decypharr files ([#2209](https://github.com/infinidysk/infinidysk/issues/2209)) ([94c3d66](https://github.com/infinidysk/infinidysk/commit/94c3d66f27d20ef89fe2c85675a1a2d7fd4cae82))
* **sab:** restore server_stats and warnings modes in the SABnzbd API ([#2199](https://github.com/infinidysk/infinidysk/issues/2199)) ([ec1d454](https://github.com/infinidysk/infinidysk/commit/ec1d454ab1b41e8a090a6791a41b35bc4f313ff8))
* **stream:** pin files to the disk cache for local playback ([#2212](https://github.com/infinidysk/infinidysk/issues/2212)) ([ec4eea6](https://github.com/infinidysk/infinidysk/commit/ec4eea6571d95763dc86981244a7695bb7ce3a0e))


### Bug Fixes

* **db:** prevent intermittent file deletion failures on SQLite ([#2226](https://github.com/infinidysk/infinidysk/issues/2226)) ([a6bb523](https://github.com/infinidysk/infinidysk/commit/a6bb523275a2bee4c1de69df9212544336e9217b))
* **health:** keep accepted Arr replacements in history after playback reports damage ([#2225](https://github.com/infinidysk/infinidysk/issues/2225)) ([b12b8ad](https://github.com/infinidysk/infinidysk/commit/b12b8ad2860468669d7d9a022a6723681eea1cfa))
* **health:** keep broken Sportarr downloads for manual action ([#2206](https://github.com/infinidysk/infinidysk/issues/2206)) ([77b5d0b](https://github.com/infinidysk/infinidysk/commit/77b5d0b49adb8012dbba11bfaa46a9f4ef1b580b))
* **health:** keep files available between playback requests ([#2230](https://github.com/infinidysk/infinidysk/issues/2230)) ([be73ce7](https://github.com/infinidysk/infinidysk/commit/be73ce7a2257098abe962e3641244076825ee638))
* **health:** keep playback damage visible when a health check finishes late ([#2217](https://github.com/infinidysk/infinidysk/issues/2217)) ([b57765a](https://github.com/infinidysk/infinidysk/commit/b57765aa3535d325b0d86d88c1a52740ee201959))
* **health:** report PAR2 size refusals before discovery ([#2231](https://github.com/infinidysk/infinidysk/issues/2231)) ([c97d99e](https://github.com/infinidysk/infinidysk/commit/c97d99e09e7ae2e7d45654c0e918a6852746dc6c))
* **import:** correct Decypharr migration readiness counts ([#2205](https://github.com/infinidysk/infinidysk/issues/2205)) ([9a024fa](https://github.com/infinidysk/infinidysk/commit/9a024fa112874b06489132921a562132d1bc4fa3))
* **import:** correct playback and seeking for Decypharr files with varying article sizes ([#2211](https://github.com/infinidysk/infinidysk/issues/2211)) ([898251d](https://github.com/infinidysk/infinidysk/commit/898251d4bfe5986e7b813ceca12b742f2150c193))
* **import:** protect symlinks and STRM files when library conversion is interrupted ([#2219](https://github.com/infinidysk/infinidysk/issues/2219)) ([c6a77cd](https://github.com/infinidysk/infinidysk/commit/c6a77cdf9448baaf358c8ccd9e535bf7bb69cfc6))
* **import:** restrict the handoff job backfill to completed C# imports ([#2229](https://github.com/infinidysk/infinidysk/issues/2229)) ([de884a3](https://github.com/infinidysk/infinidysk/commit/de884a3a6d19fb6b72db4aca08c164d45b87db52))
* **metrics:** keep remove-unread observation window across updates during WebDAV playback ([#2210](https://github.com/infinidysk/infinidysk/issues/2210)) ([f5c56e3](https://github.com/infinidysk/infinidysk/commit/f5c56e3b5b7abe87155c8c8cfdaccd3819716603))
* **mount:** prevent FUSE startup hangs and recover after busy shutdowns ([#2221](https://github.com/infinidysk/infinidysk/issues/2221)) ([b918199](https://github.com/infinidysk/infinidysk/commit/b918199517f1076701f6b0921a8f9db51b0c1adb))
* **nntp:** stop stalled providers from repeatedly interrupting playback while keeping fallback available ([#2228](https://github.com/infinidysk/infinidysk/issues/2228)) ([4eafe42](https://github.com/infinidysk/infinidysk/commit/4eafe42f39271eb947263685f125ed4239fd1b2b))
* **par2:** free repair space while keeping database rollback available ([#2232](https://github.com/infinidysk/infinidysk/issues/2232)) ([318829c](https://github.com/infinidysk/infinidysk/commit/318829c022cd91851387ee503bac45a3491a55f5))
* **par2:** keep repairs working when FUSE is unavailable ([#2208](https://github.com/infinidysk/infinidysk/issues/2208)) ([aac3f59](https://github.com/infinidysk/infinidysk/commit/aac3f59c5c2978e664d7df9d2e023cd57f84260e))
* **par2:** read rollback patch IDs from SQLite table rows ([#2234](https://github.com/infinidysk/infinidysk/issues/2234)) ([e21dee9](https://github.com/infinidysk/infinidysk/commit/e21dee9c7c02b6399f7b47264ee0302f8fea4610))
* **par2:** stop PAR2 discovery from running out of memory on releases with many recovery volumes ([#2201](https://github.com/infinidysk/infinidysk/issues/2201)) ([1353687](https://github.com/infinidysk/infinidysk/commit/13536870256d69699964503d832c608ca4911251))
* **par2:** stop PAR2 repair from running out of memory during reconstruction ([#2202](https://github.com/infinidysk/infinidysk/issues/2202)) ([50fc0a1](https://github.com/infinidysk/infinidysk/commit/50fc0a1da4dfd9619126c6615d76ffc0d278fb5e))
* **queue:** keep misnamed or obfuscated PAR2 files out of the library ([#2227](https://github.com/infinidysk/infinidysk/issues/2227)) ([ae98092](https://github.com/infinidysk/infinidysk/commit/ae980921fec773b8e058c7fab0fecb2d8dd7b4ac))
* **stream:** prefer ready peers on other backbones for playback hedges ([#2214](https://github.com/infinidysk/infinidysk/issues/2214)) ([53c424d](https://github.com/infinidysk/infinidysk/commit/53c424d0dbb5d0939378bd18211707aa32787332))


### Performance Improvements

* **import:** speed up article checks on large provider pools ([#2215](https://github.com/infinidysk/infinidysk/issues/2215)) ([c4034cd](https://github.com/infinidysk/infinidysk/commit/c4034cd6f8d336a4d739c9e542302fd6c113cff9))
* **stream:** reduce playback stalls when a read-ahead download goes silent ([#2218](https://github.com/infinidysk/infinidysk/issues/2218)) ([12391f3](https://github.com/infinidysk/infinidysk/commit/12391f3e5ea870dbed4d2ea56cfaf0470b4fee91))

## [2.2.0](https://github.com/infinidysk/infinidysk/compare/v2.1.0...v2.2.0) (2026-12-14)


### Features

* **api:** expose memory breakdown in Prometheus metrics and support packs ([#2164](https://github.com/infinidysk/infinidysk/issues/2164)) ([9812d44](https://github.com/infinidysk/infinidysk/commit/9812d44679539939c3595f2936f58b36498da610))
* **import:** import AES-encrypted, nested, and PostgreSQL altmount installs ([#2187](https://github.com/infinidysk/infinidysk/issues/2187)) ([5a8f942](https://github.com/infinidysk/infinidysk/commit/5a8f942cd9ae3ff8527bf01039aa880786dbb451))
* **import:** import altmount libraries, history, and settings into a fresh config ([#2159](https://github.com/infinidysk/infinidysk/issues/2159)) ([b280faf](https://github.com/infinidysk/infinidysk/commit/b280faf68ea49b74a497c8cc2aee6d565eecad94))
* **import:** keep existing altmount symlinks and STRM links playing after migration ([#2171](https://github.com/infinidysk/infinidysk/issues/2171)) ([9c70554](https://github.com/infinidysk/infinidysk/commit/9c705546c7138908569e470d2cc403b45d126382))
* **import:** preview what an altmount install would carry over with import-report ([#2145](https://github.com/infinidysk/infinidysk/issues/2145)) ([53db81e](https://github.com/infinidysk/infinidysk/commit/53db81e386abc57ae8ae35d1b60a6bb39ae59c92))
* **import:** rewrite migrated altmount links in place, retire compatibility automatically, and warn on old Arr webhooks ([#2186](https://github.com/infinidysk/infinidysk/issues/2186)) ([f1e0572](https://github.com/infinidysk/infinidysk/commit/f1e0572a2553121366f766cf9bf0d6d71909a24f))
* **mount:** let FUSE clients delete downloads in categories no Arr uses (experiment) ([#2155](https://github.com/infinidysk/infinidysk/issues/2155)) ([5c8cfa3](https://github.com/infinidysk/infinidysk/commit/5c8cfa3d7e10e79e8f9a3b9773be0b692363baac))
* **sab:** answer the SAB API at /sabnzbd/api too ([#2143](https://github.com/infinidysk/infinidysk/issues/2143)) ([23ba5a6](https://github.com/infinidysk/infinidysk/commit/23ba5a62f3c45132f761d6c78ea08603a012dba8))
* **ui:** show what is new after an upgrade ([#2122](https://github.com/infinidysk/infinidysk/issues/2122)) ([faa3ba8](https://github.com/infinidysk/infinidysk/commit/faa3ba8f99fce9dce8d9addf32c613989be5dae6))
* **webdav:** delete downloads in categories no Arr uses from a file manager (experiment) ([#2144](https://github.com/infinidysk/infinidysk/issues/2144)) ([a9c4709](https://github.com/infinidysk/infinidysk/commit/a9c4709436ef17a580b92c6e99bf2b507d51e7f0))


### Bug Fixes

* **archive:** malformed 7z headers can no longer allocate unbounded memory ([#2173](https://github.com/infinidysk/infinidysk/issues/2173)) ([c9ce74c](https://github.com/infinidysk/infinidysk/commit/c9ce74ccfd19ed7f62cdd12252f9e20c5d59f6dc))
* **archive:** stop 7-byte 7z integers from shifting past u8 width ([#2177](https://github.com/infinidysk/infinidysk/issues/2177)) ([38edc13](https://github.com/infinidysk/infinidysk/commit/38edc1345c4ed25bea1abba7a797791b24b8010a))
* **db:** release transaction locks before returning when a database update is skipped ([#2198](https://github.com/infinidysk/infinidysk/issues/2198)) ([6707108](https://github.com/infinidysk/infinidysk/commit/6707108fd3b75880cf17b8d0545c8a498afd471f))
* **deps:** Bump rcgen ([#2129](https://github.com/infinidysk/infinidysk/issues/2129)) ([484fb9b](https://github.com/infinidysk/infinidysk/commit/484fb9b479fd80184fbd0f7d738efe5db0e72fa4))
* **deps:** Bump serde_json ([#2161](https://github.com/infinidysk/infinidysk/issues/2161)) ([4047749](https://github.com/infinidysk/infinidysk/commit/4047749eea8709bb75f0137015421baa421555f0))
* **deps:** Bump the cargo-minor-patch group across 1 directory with 5 updates ([#2197](https://github.com/infinidysk/infinidysk/issues/2197)) ([fc7afd1](https://github.com/infinidysk/infinidysk/commit/fc7afd1adf455dd9ebf980fc947369c004424b50))
* **deps:** Bump the cargo-minor-patch group with 3 updates ([#2180](https://github.com/infinidysk/infinidysk/issues/2180)) ([2ec5abe](https://github.com/infinidysk/infinidysk/commit/2ec5abe8cbc14e8039ef5dfb7ab779ad6d731975))
* **deps:** Bump the npm-minor-patch group in /ui with 4 updates ([#2128](https://github.com/infinidysk/infinidysk/issues/2128)) ([a5fb4db](https://github.com/infinidysk/infinidysk/commit/a5fb4db8aa8caeba2b0fec8be4bff1eb81b1b2b7))
* **deps:** Bump the npm-minor-patch group in /ui with 4 updates ([#2160](https://github.com/infinidysk/infinidysk/issues/2160)) ([3f0da05](https://github.com/infinidysk/infinidysk/commit/3f0da057a861b9eba7f75294b16b909efad47df4))
* **deps:** Bump the npm-minor-patch group in /ui with 4 updates ([#2169](https://github.com/infinidysk/infinidysk/issues/2169)) ([5b67453](https://github.com/infinidysk/infinidysk/commit/5b6745392d0e6b63e6f768c2859c513bdeda9cbc))
* **deps:** Bump the npm-minor-patch group in /ui with 4 updates ([#2190](https://github.com/infinidysk/infinidysk/issues/2190)) ([606ff45](https://github.com/infinidysk/infinidysk/commit/606ff458f2232242fff5536a99e719ba344c8e65))
* **health:** check MP4 container structure for files stored in encrypted archive slices ([#2157](https://github.com/infinidysk/infinidysk/issues/2157)) ([750515b](https://github.com/infinidysk/infinidysk/commit/750515bc1dd6ea7d2954636a4621e8d7f5c489a2))
* **import:** reassigning a file in Sonarr or Radarr no longer breaks its symlink ([#2125](https://github.com/infinidysk/infinidysk/issues/2125)) ([9501845](https://github.com/infinidysk/infinidysk/commit/9501845cacbc8a650853f50700077a64e727b9a5))
* **mount:** update infinidysk-fuse to 0.13.0 and retry busy unmounts ([#2170](https://github.com/infinidysk/infinidysk/issues/2170)) ([8638eee](https://github.com/infinidysk/infinidysk/commit/8638eeeeff37d73e8c172546d984184b8489ce38)), closes [#2156](https://github.com/infinidysk/infinidysk/issues/2156)
* **nntp:** fail over faster when a provider stops answering ([#2132](https://github.com/infinidysk/infinidysk/issues/2132)) ([5ab8127](https://github.com/infinidysk/infinidysk/commit/5ab8127bc629eb2d3acc96b3fc7769dc93b40f89))
* **nntp:** hitting one provider's quota no longer stalls missing articles on other providers ([#2158](https://github.com/infinidysk/infinidysk/issues/2158)) ([5d0f4ce](https://github.com/infinidysk/infinidysk/commit/5d0f4cea05da7c8d89d1d26bfadb1dcc6be2e326))
* **par2:** malformed PAR2 files can no longer cause quadratic CPU spikes ([#2174](https://github.com/infinidysk/infinidysk/issues/2174)) ([73c18dc](https://github.com/infinidysk/infinidysk/commit/73c18dc0865aa1534194906c66e73c80165c9cae))
* **queue:** long filenames that truncate to Windows reserved names are prefixed safely ([#2172](https://github.com/infinidysk/infinidysk/issues/2172)) ([a8cfeb8](https://github.com/infinidysk/infinidysk/commit/a8cfeb89d22dc4450a60d63ed86a49fc221173f7))
* **stream:** recover quickly when a provider goes silent mid-article ([#2140](https://github.com/infinidysk/infinidysk/issues/2140)) ([57ada31](https://github.com/infinidysk/infinidysk/commit/57ada318415bedb5b5fe078680546ad91bbf6197))
* **stream:** seeks and new streams no longer wait behind another stream's read-ahead ([#2138](https://github.com/infinidysk/infinidysk/issues/2138)) ([d0a19e7](https://github.com/infinidysk/infinidysk/commit/d0a19e7a83c4ffa9f837e554e230860c5c56a6de))


### Performance Improvements

* **nntp:** keep playback smooth when one provider connection stalls or hangs ([#2137](https://github.com/infinidysk/infinidysk/issues/2137)) ([6a61164](https://github.com/infinidysk/infinidysk/commit/6a611643bb15ef32527e612bf5e17426f91a8e60))
* **nntp:** reduce TLS download CPU and speed up first-chunk reads ([#2136](https://github.com/infinidysk/infinidysk/issues/2136)) ([f051789](https://github.com/infinidysk/infinidysk/commit/f051789b20561458e679670fae73803ab5627b91))
* reduce idle memory retention and warn when memory limits are too tight ([#2165](https://github.com/infinidysk/infinidysk/issues/2165)) ([c2b4b93](https://github.com/infinidysk/infinidysk/commit/c2b4b936b1e0635d0b9c02a85d8f5d12f9a5a1fe))
* **stream:** recover playback startup latency and lower CPU usage on real Usenet providers ([#2163](https://github.com/infinidysk/infinidysk/issues/2163)) ([507c356](https://github.com/infinidysk/infinidysk/commit/507c356459349fb026b35ba6b09e5c83d3923dd7))
* **stream:** rescue stalled playback faster without wasting duplicate downloads on slow providers ([#2139](https://github.com/infinidysk/infinidysk/issues/2139)) ([eaa3ca0](https://github.com/infinidysk/infinidysk/commit/eaa3ca05ca8963b69644d77ab77c2c658e02086b))
* **stream:** speed up playback seeks and startup under prefetch load ([#2141](https://github.com/infinidysk/infinidysk/issues/2141)) ([6d873df](https://github.com/infinidysk/infinidysk/commit/6d873dfbfffa7bb703aff3c77dbd2a90b43bf218))
* **webdav:** reduce CPU usage when streaming archives and encrypted files ([#2135](https://github.com/infinidysk/infinidysk/issues/2135)) ([a6bd6a0](https://github.com/infinidysk/infinidysk/commit/a6bd6a0e326d74ec2d9ae2b4423de686eb871b24))


### Build System

* **yenc:** replace rapidyenc with simd-yenc and remove CMake ([#1976](https://github.com/infinidysk/infinidysk/issues/1976)) ([d3c1035](https://github.com/infinidysk/infinidysk/commit/d3c10356b333e8b24cda7dec44220ef2020ac2e2))

## [2.1.0](https://github.com/infinidysk/infinidysk/compare/v2.0.0...v2.1.0) (2026-12-06)


### Features

* **api:** find the admin API reference from Settings, with an optional API browser ([#2089](https://github.com/infinidysk/infinidysk/issues/2089)) ([c5f02f7](https://github.com/infinidysk/infinidysk/commit/c5f02f75ff498819f275c738c327f134386cb437))
* **api:** the admin API tells how each install gets a newer version ([#2085](https://github.com/infinidysk/infinidysk/issues/2085)) ([91a3996](https://github.com/infinidysk/infinidysk/commit/91a399695ae89f7ed20d572235f754be842ab657))
* **health:** stop repeated automatic replacements of the same episode or movie, and show whether a replacement passed its health check ([#2019](https://github.com/infinidysk/infinidysk/issues/2019)) ([28f4954](https://github.com/infinidysk/infinidysk/commit/28f4954798769cea31e3ee2e1fecb12fbbdec186))
* **nntp:** route every Usenet provider connection through an optional SOCKS5 proxy ([#2021](https://github.com/infinidysk/infinidysk/issues/2021)) ([7e1053a](https://github.com/infinidysk/infinidysk/commit/7e1053af7f49b506907ba36b772eaab3221bf80e))
* **queue:** add a maintenance job to remove unread downloads in unowned categories ([#2056](https://github.com/infinidysk/infinidysk/issues/2056)) ([b4c7688](https://github.com/infinidysk/infinidysk/commit/b4c7688ff85aaf06302b1898711598d3ef5f4fb0))
* **queue:** stored RAR volumes inside an encrypted 7z now import as one playable video ([#2069](https://github.com/infinidysk/infinidysk/issues/2069)) ([869d238](https://github.com/infinidysk/infinidysk/commit/869d2386525b3c3f9c03571225ed34e59f8042c7))
* **sab:** the API browser documents the SABnzbd API ([#2090](https://github.com/infinidysk/infinidysk/issues/2090)) ([36ffb26](https://github.com/infinidysk/infinidysk/commit/36ffb263c25391909e557e46851fce931fcc3d5e))
* **ui:** add English (Straya), an opt-in joke language ([#2113](https://github.com/infinidysk/infinidysk/issues/2113)) ([fbe6d2b](https://github.com/infinidysk/infinidysk/commit/fbe6d2b474b118bbb5deae9c7aaa5414ca85f9dc)), closes [#2049](https://github.com/infinidysk/infinidysk/issues/2049)
* **ui:** archive installs can update from the System page ([#2091](https://github.com/infinidysk/infinidysk/issues/2091)) ([efaee23](https://github.com/infinidysk/infinidysk/commit/efaee2387a53e76bd7b5e20f41589f1e89fe2170))
* **ui:** remove files and whole folders straight from the Explorer row menu ([#2014](https://github.com/infinidysk/infinidysk/issues/2014)) ([e934376](https://github.com/infinidysk/infinidysk/commit/e93437634a6e6c75d7629dd2080669aa74da2036))
* **ui:** the admin UI is available in German, with a language choice in the account menu ([#2109](https://github.com/infinidysk/infinidysk/issues/2109)) ([52ac9c0](https://github.com/infinidysk/infinidysk/commit/52ac9c0269dcdb28d2d58e16134e28c1492da100))


### Bug Fixes

* **api:** say that the previous version was put back by hand after a failed update ([#2097](https://github.com/infinidysk/infinidysk/issues/2097)) ([e4a6cfb](https://github.com/infinidysk/infinidysk/commit/e4a6cfbcfd6b5b0ed098f029e156a804c3f65e08))
* **api:** support bundles no longer leak API keys spelled with a hyphen or other common names ([#2003](https://github.com/infinidysk/infinidysk/issues/2003)) ([3ff7678](https://github.com/infinidysk/infinidysk/commit/3ff76785f5d14d252e0dd95ba8764c9c3f7af6b9))
* **arr:** a season pack at the end of a very long Arr queue is no longer judged on part of its episodes ([#2032](https://github.com/infinidysk/infinidysk/issues/2032)) ([9058550](https://github.com/infinidysk/infinidysk/commit/9058550e8af2cc641c5bbcc47c1aefe16c7e4bce))
* **arr:** show when an Arr queue is too long to read in full ([#2031](https://github.com/infinidysk/infinidysk/issues/2031)) ([5064137](https://github.com/infinidysk/infinidysk/commit/5064137acd4384d818e2bf7e710cf4e846fc66f1))
* **auth:** repeated wrong passwords now slow down sign-in from that client ([#2001](https://github.com/infinidysk/infinidysk/issues/2001)) ([071aca7](https://github.com/infinidysk/infinidysk/commit/071aca7036623640fc67d7fcbb8deb76850fdd97))
* **db:** a download that returns to history while remove unlinked files runs is kept on PostgreSQL ([#2017](https://github.com/infinidysk/infinidysk/issues/2017)) ([c43d1d4](https://github.com/infinidysk/infinidysk/commit/c43d1d4bc9861094bd7b7eca737cf98fa70655c2))
* **db:** fold names in Rust for searches and sibling-name checks ([#2010](https://github.com/infinidysk/infinidysk/issues/2010)) ([aa4946b](https://github.com/infinidysk/infinidysk/commit/aa4946b083409f2b1eaec08823fba176fce452ad))
* **db:** keep PostgreSQL passwords out of error messages ([#2064](https://github.com/infinidysk/infinidysk/issues/2064)) ([157bf2b](https://github.com/infinidysk/infinidysk/commit/157bf2bc3817d756826ae6e4352d0e9f3f33db5a))
* **db:** no SQLite WAL file is left behind after shutdown or a failed database open ([#2078](https://github.com/infinidysk/infinidysk/issues/2078)) ([1631e7d](https://github.com/infinidysk/infinidysk/commit/1631e7d0d8c4256cf131d307923da7668577a326))
* **deps:** Bump cross-spawn from 7.0.6 to 7.1.2 in /ui ([#2046](https://github.com/infinidysk/infinidysk/issues/2046)) ([72fae40](https://github.com/infinidysk/infinidysk/commit/72fae40e8f1cae83917e12e6c00a955a1c473dad))
* **deps:** Bump encoding_rs ([#2052](https://github.com/infinidysk/infinidysk/issues/2052)) ([4ce1b8f](https://github.com/infinidysk/infinidysk/commit/4ce1b8fbd36b474590967c7b921611996a7982b9))
* **deps:** Bump ipnet ([#2041](https://github.com/infinidysk/infinidysk/issues/2041)) ([c886451](https://github.com/infinidysk/infinidysk/commit/c88645166fd1cc5cff4f0b53dbf8591f27f26e7e))
* **deps:** Bump lucide-react in /ui in the npm-minor-patch group ([#2039](https://github.com/infinidysk/infinidysk/issues/2039)) ([fd49b76](https://github.com/infinidysk/infinidysk/commit/fd49b76ed608dcd2843216c25929f1b5ab5c2e82))
* **deps:** Bump minimatch from 11.0.9 to 11.0.10 in /ui ([#2100](https://github.com/infinidysk/infinidysk/issues/2100)) ([9412056](https://github.com/infinidysk/infinidysk/commit/9412056c6686c0643f8f4ddba53f507fab45e79a))
* **deps:** Bump the cargo-minor-patch group with 2 updates ([#2099](https://github.com/infinidysk/infinidysk/issues/2099)) ([04cbd1a](https://github.com/infinidysk/infinidysk/commit/04cbd1ab34497edb31198c458b175816506c07b5))
* **deps:** Bump the npm-minor-patch group in /ui with 4 updates ([#2111](https://github.com/infinidysk/infinidysk/issues/2111)) ([07c493c](https://github.com/infinidysk/infinidysk/commit/07c493cc42a0b84563e90534c7a04a161f8b3e36))
* **deps:** update infinidysk-fuse to 0.12.0 ([#2020](https://github.com/infinidysk/infinidysk/issues/2020)) ([2624fee](https://github.com/infinidysk/infinidysk/commit/2624feeb730553f3a3a83fd5ed1b0fa77b7b161c))
* **deps:** update pin-project-lite to 0.2.19 ([#2059](https://github.com/infinidysk/infinidysk/issues/2059)) ([149dff1](https://github.com/infinidysk/infinidysk/commit/149dff1de4bef44a949f0bfecddbb797d72da9b5))
* **docker:** copy vendored crates before cargo chef cook ([#2103](https://github.com/infinidysk/infinidysk/issues/2103)) ([b3e6e79](https://github.com/infinidysk/infinidysk/commit/b3e6e79d43cb0682b2351b97a99a4f02df7b95a3))
* **docker:** preserve the v prefix on rolling release tags ([#2045](https://github.com/infinidysk/infinidysk/issues/2045)) ([5c4b74b](https://github.com/infinidysk/infinidysk/commit/5c4b74b6ad4c3939f6ab19e8b538d94a283e8295))
* **health:** a playback problem no longer erases damage a health check had just recorded ([#2023](https://github.com/infinidysk/infinidysk/issues/2023)) ([55c3ff3](https://github.com/infinidysk/infinidysk/commit/55c3ff34912149ff2f7e6ae0f954ed7499fa023c))
* **health:** a restart no longer blocklists a repair's release again in its Arr ([#2007](https://github.com/infinidysk/infinidysk/issues/2007)) ([635bd8a](https://github.com/infinidysk/infinidysk/commit/635bd8aec0cf575db369807b377388d93e81cfc7))
* **health:** check suspect files before new imports once confirmation is due ([#2012](https://github.com/infinidysk/infinidysk/issues/2012)) ([b42615e](https://github.com/infinidysk/infinidysk/commit/b42615ed372439be8da49bd6bc9787a64a2678cb))
* **import:** a hung library mount no longer stops Arrs from adding downloads ([#2029](https://github.com/infinidysk/infinidysk/issues/2029)) ([e07e61f](https://github.com/infinidysk/infinidysk/commit/e07e61fc97abaf38d5480c401092e5234ad233b4))
* **import:** installs upgraded from 1.x no longer lose library links to files the import skipped ([#2011](https://github.com/infinidysk/infinidysk/issues/2011)) ([70764e4](https://github.com/infinidysk/infinidysk/commit/70764e49765a99e15cd10c410f3449886e107428))
* **import:** STRM files carried over from 1.x are cleaned up with their download history ([#2004](https://github.com/infinidysk/infinidysk/issues/2004)) ([968cc07](https://github.com/infinidysk/infinidysk/commit/968cc07d8b1857caba408104dd221babaaf52c96))
* **import:** the dead link review no longer ends early or removes a link you did not confirm ([#2048](https://github.com/infinidysk/infinidysk/issues/2048)) ([32c03a1](https://github.com/infinidysk/infinidysk/commit/32c03a1faa9978744b476e45e617194d92c01a07))
* **mount:** the mount background request setting now applies in rootless containers and from the first read ([#2030](https://github.com/infinidysk/infinidysk/issues/2030)) ([7559656](https://github.com/infinidysk/infinidysk/commit/755965647366c4c05eeff14b5ae4b9ea4c06d51b))
* **mount:** warn about a private parent mount on Kubernetes and other containers ([#2027](https://github.com/infinidysk/infinidysk/issues/2027)) ([e119eed](https://github.com/infinidysk/infinidysk/commit/e119eed1837fb680ab5fd4755c26f3fde235b44e))
* **nntp:** a provider connection that falls out of step no longer serves the wrong article ([#2079](https://github.com/infinidysk/infinidysk/issues/2079)) ([915425a](https://github.com/infinidysk/infinidysk/commit/915425a0123b72cceb1fb24bc2e5d021e098d977))
* **nntp:** a provider that rejects the login pauses and retries on its own, with a retry button ([#2080](https://github.com/infinidysk/infinidysk/issues/2080)) ([22f38a2](https://github.com/infinidysk/infinidysk/commit/22f38a224acc5187e8348e975982bbbd65776a6f))
* **queue:** an import stuck on hung provider requests is retried even with a small connection limit ([#2009](https://github.com/infinidysk/infinidysk/issues/2009)) ([bfca460](https://github.com/infinidysk/infinidysk/commit/bfca4607799ce5efde8d083159a743faecf4e402))
* **queue:** an NZB that lists the same article twice and lacks another no longer imports as complete ([#2093](https://github.com/infinidysk/infinidysk/issues/2093)) ([217840d](https://github.com/infinidysk/infinidysk/commit/217840d7f9418c481aa43478ecb58a32c4872ca6))
* **queue:** an NZB with a duplicate article listed early now imports ([#2025](https://github.com/infinidysk/infinidysk/issues/2025)) ([a1c70f0](https://github.com/infinidysk/infinidysk/commit/a1c70f05e26c094446000c2ecef7fc5a525b635d))
* **queue:** bzip2-compressed and UTF-16 NZBs now import instead of failing ([#2024](https://github.com/infinidysk/infinidysk/issues/2024)) ([694c0e2](https://github.com/infinidysk/infinidysk/commit/694c0e275bb8ba6e86b648f45d76645ff6cbff14))
* **queue:** deleting a job that is downloading stops it right away ([#2005](https://github.com/infinidysk/infinidysk/issues/2005)) ([5df2810](https://github.com/infinidysk/infinidysk/commit/5df2810b09e46b9c3889e9425decd3d01a8b5661))
* **queue:** RAR sets whose file name changes after the first volume now import instead of failing with "RAR volumes are missing" ([#2084](https://github.com/infinidysk/infinidysk/issues/2084)) ([7423799](https://github.com/infinidysk/infinidysk/commit/7423799f4f448bd5fab8976d4c742eef5d663e39))
* remove unlinked files no longer deletes a file after one run that could not see its link ([#2015](https://github.com/infinidysk/infinidysk/issues/2015)) ([f6caee4](https://github.com/infinidysk/infinidysk/commit/f6caee4cb8e1df87d2402141584c3693ff984504))
* remove unlinked files waits for review when part of the library looks out of view ([#2016](https://github.com/infinidysk/infinidysk/issues/2016)) ([f0ff5ca](https://github.com/infinidysk/infinidysk/commit/f0ff5cadcfe855a383a469ec725e99460a65de15))
* **sab:** jobs added by URL take the indexer's NZB name instead of a time-based name ([#2028](https://github.com/infinidysk/infinidysk/issues/2028)) ([d8a24e3](https://github.com/infinidysk/infinidysk/commit/d8a24e338f3c40e1b42cfce2c0cd796f78bdb3ac))
* **sab:** support nested playback files and unread cleanup in shared categories ([#2094](https://github.com/infinidysk/infinidysk/issues/2094)) ([4022baf](https://github.com/infinidysk/infinidysk/commit/4022baf670e09235170dda0b483fc3fb985c53bb))
* **stream:** validate article placement using decoded length ([#2057](https://github.com/infinidysk/infinidysk/issues/2057)) ([6112597](https://github.com/infinidysk/infinidysk/commit/611259783ea8e4e35b4e490c1d22b27869d0cea2))
* **ui:** add German text for the Explorer file counts and the language error ([#2114](https://github.com/infinidysk/infinidysk/issues/2114)) ([db34a3c](https://github.com/infinidysk/infinidysk/commit/db34a3c37ff18087d0bfbfd30c0a1837c389a524)), closes [#2049](https://github.com/infinidysk/infinidysk/issues/2049)
* **ui:** amber warning icons, phone layouts, file details in a side sheet and clearer login errors ([#2081](https://github.com/infinidysk/infinidysk/issues/2081)) ([199fc0d](https://github.com/infinidysk/infinidysk/commit/199fc0d10235c1833b5e78e268e22f20e62cd482))
* **ui:** counts of 1,000 and more show digit grouping on every page ([#2101](https://github.com/infinidysk/infinidysk/issues/2101)) ([7a93a77](https://github.com/infinidysk/infinidysk/commit/7a93a778d8cf5b7cea899390848be8f39d9dc1d3))
* **ui:** German wording review ([#2121](https://github.com/infinidysk/infinidysk/issues/2121)) ([9ee0cfa](https://github.com/infinidysk/infinidysk/commit/9ee0cfaf358f176064086ba83bc524a3e62132e7))
* **ui:** keep Explorer file details readable on narrow screens ([#2013](https://github.com/infinidysk/infinidysk/issues/2013)) ([15e4066](https://github.com/infinidysk/infinidysk/commit/15e4066b02b2f6943f3f0499d4c5d73ca129b5a6))
* **ui:** pick the folder plural on its own in Explorer counts ([#2110](https://github.com/infinidysk/infinidysk/issues/2110)) ([111bc5f](https://github.com/infinidysk/infinidysk/commit/111bc5fd5ba49192953051b386effea69da8d85d)), closes [#2049](https://github.com/infinidysk/infinidysk/issues/2049)
* **ui:** provider speed tests report the full speed the provider delivered ([#2063](https://github.com/infinidysk/infinidysk/issues/2063)) ([466c477](https://github.com/infinidysk/infinidysk/commit/466c4770953ff327ac84cd0153a20696ced8e209))
* **ui:** say which downloads a confirmed unread cleanup dry run removes ([#2116](https://github.com/infinidysk/infinidysk/issues/2116)) ([e21e684](https://github.com/infinidysk/infinidysk/commit/e21e68487cc49461c878d546647b8bf9f73a1c6a))
* **ui:** the Health page shows how many files need action, pages through all of them and updates as files change ([#2095](https://github.com/infinidysk/infinidysk/issues/2095)) ([ad1cbe0](https://github.com/infinidysk/infinidysk/commit/ad1cbe01ed404b275a5a6c11cedbfbfef7a1b1c2))
* **ui:** the Queue fits phone screens, and the theme and language menu is easier to find ([#2117](https://github.com/infinidysk/infinidysk/issues/2117)) ([5dfec5c](https://github.com/infinidysk/infinidysk/commit/5dfec5c1f1f23f9c96ec880bc97d406defa4de91))
* **webdav:** a restart no longer loses the count of STRM files still using the 1.x link form ([#2006](https://github.com/infinidysk/infinidysk/issues/2006)) ([5cfaf14](https://github.com/infinidysk/infinidysk/commit/5cfaf14df157e3d275a9ff1cb32939967478a50c))
* **webdav:** links an Arr deleted from completed downloads no longer come back during a long import ([#2008](https://github.com/infinidysk/infinidysk/issues/2008)) ([12d00e0](https://github.com/infinidysk/infinidysk/commit/12d00e040045482c3f7c13d09e0af2dd52f082b2))


### Performance Improvements

* **queue:** borrow segment IDs during import checks ([#2058](https://github.com/infinidysk/infinidysk/issues/2058)) ([462b0d0](https://github.com/infinidysk/infinidysk/commit/462b0d02ac32828264b90ee27d6644ff5fa88703))
* **queue:** importing a release split into many RAR volumes needs less memory ([#2061](https://github.com/infinidysk/infinidysk/issues/2061)) ([7c6c5d7](https://github.com/infinidysk/infinidysk/commit/7c6c5d711a23eb4488c73ae4e6a27a89197894cc))
* **stream:** reading a segment that is still downloading uses less CPU ([#2043](https://github.com/infinidysk/infinidysk/issues/2043)) ([b91be24](https://github.com/infinidysk/infinidysk/commit/b91be24a57b0c1311f86c356ef44bd3cee934b9e))

## [2.0.0](https://github.com/infinidysk/infinidysk/compare/v2.0.0-beta.12...v2.0.0) (2026-12-01)


### Build System

* 2.0.0 is the first stable 2.x release, with latest and 2 image tags ([#2000](https://github.com/infinidysk/infinidysk/issues/2000)) ([9c78d88](https://github.com/infinidysk/infinidysk/commit/9c78d88e2aef085daa8a8a67fabdcef04f9f84ee))

## [2.0.0-beta.12](https://github.com/infinidysk/infinidysk/compare/v2.0.0-beta.11...v2.0.0-beta.12) (2026-11-30)


### ⚠ BREAKING CHANGES

* **api:** startup now fails on unknown INFINIDYSK__ names, out-of-range env values and env list entries without an id. Add a UUID "id" to every entry of INFINIDYSK__PROVIDERS and INFINIDYSK__ARR_INSTANCES.

### Features

* **api:** support full headless deployment ([#1970](https://github.com/infinidysk/infinidysk/issues/1970)) ([12f1dc2](https://github.com/infinidysk/infinidysk/commit/12f1dc2aaa095f88e289d61092dd5f4bf0a3eacf))
* **docker:** let the Helm chart rename its resources and annotate the pod ([#1984](https://github.com/infinidysk/infinidysk/issues/1984)) ([6903fbc](https://github.com/infinidysk/infinidysk/commit/6903fbcdac186c36b99e2b61e95cceadbb99532b))
* **metrics:** log the observed RSS drop for idle memory trims ([#1968](https://github.com/infinidysk/infinidysk/issues/1968)) ([89db517](https://github.com/infinidysk/infinidysk/commit/89db51738ba6517c72f7972fbc3f7d6d68c13008))


### Bug Fixes

* **api:** idle memory trim no longer stays blocked by files that are opened but not read ([#1962](https://github.com/infinidysk/infinidysk/issues/1962)) ([7831229](https://github.com/infinidysk/infinidysk/commit/78312298cf3877bcaaeb9f77c93cc191f29f08e8))
* **deps:** Bump the cargo-minor-patch group with 8 updates ([#1978](https://github.com/infinidysk/infinidysk/issues/1978)) ([b72ffe2](https://github.com/infinidysk/infinidysk/commit/b72ffe2eab9a1001dc80618e33cac9c11ecb36c8))
* **deps:** Bump the npm-minor-patch group in /ui with 6 updates ([#1979](https://github.com/infinidysk/infinidysk/issues/1979)) ([be6c714](https://github.com/infinidysk/infinidysk/commit/be6c714851d2f6fac565b9d5c95be01f2867e877))
* **deps:** update curve25519-dalek to 5.1.0 and sha2 to 0.11.3 ([#1994](https://github.com/infinidysk/infinidysk/issues/1994)) ([e10392e](https://github.com/infinidysk/infinidysk/commit/e10392eb416222ef1b8d334eff4353e167fff0fc))
* **mount:** a replacement container waits for the old one to stop instead of taking over its mount ([#1974](https://github.com/infinidysk/infinidysk/issues/1974)) ([1ff32e8](https://github.com/infinidysk/infinidysk/commit/1ff32e8c03f67c36c90fa562ee7ab46db62b473b))
* **nntp:** a provider that serves another post's article under a segment's id is recognised as a wrong copy ([#1986](https://github.com/infinidysk/infinidysk/issues/1986)) ([6f5d481](https://github.com/infinidysk/infinidysk/commit/6f5d48151fe69b02b580e8fd1a7e185f4a08bd9c))
* **queue:** honor the service umask for completed STRM downloads ([#1975](https://github.com/infinidysk/infinidysk/issues/1975)) ([d10771b](https://github.com/infinidysk/infinidysk/commit/d10771b08e6b18542d2d840d4a84691c0f6b1457))
* **stream:** a segment no longer plays as another post's article when another provider has the right one ([#1987](https://github.com/infinidysk/infinidysk/issues/1987)) ([e733756](https://github.com/infinidysk/infinidysk/commit/e7337567d1607992c39710e342ea4e88ca8fe034))
* **stream:** a wrong article kept in the segment cache is no longer played in place of the right one ([#1988](https://github.com/infinidysk/infinidysk/issues/1988)) ([5ce29fc](https://github.com/infinidysk/infinidysk/commit/5ce29fc6554edc30ba21e230f81b74ced1dd666d))
* **stream:** playback no longer joins two providers' copies of a segment when the first one fails partway ([#1989](https://github.com/infinidysk/infinidysk/issues/1989)) ([311f5d4](https://github.com/infinidysk/infinidysk/commit/311f5d48dd049931c58fe33dcbb3c2533f2d74a6)), closes [#1915](https://github.com/infinidysk/infinidysk/issues/1915)
* **ui:** live data keeps updating behind nginx-style reverse proxies ([#1965](https://github.com/infinidysk/infinidysk/issues/1965)) ([67b02a6](https://github.com/infinidysk/infinidysk/commit/67b02a6ee3c71d6b9ec9bf0f1f4b2902427846ed))
* **webdav:** a paused or stuck player no longer keeps its read open forever ([#1993](https://github.com/infinidysk/infinidysk/issues/1993)) ([98227d8](https://github.com/infinidysk/infinidysk/commit/98227d8bb3e80b3f218eb841e0ce4b9e768e80f7))


### Build System

* **docker:** publish a nightly infinidysk-next image from main ([#1967](https://github.com/infinidysk/infinidysk/issues/1967)) ([29468de](https://github.com/infinidysk/infinidysk/commit/29468de7f1bedeb09b41bb116e8ec85232a91a80))
* **docker:** publish an official Helm chart for Kubernetes installs ([#1972](https://github.com/infinidysk/infinidysk/issues/1972)) ([0e4eca2](https://github.com/infinidysk/infinidysk/commit/0e4eca2392b86d8e02774581839e047bfe0075bf))
* **yenc:** build from source without a git submodule or CMake ([#1973](https://github.com/infinidysk/infinidysk/issues/1973)) ([b200d65](https://github.com/infinidysk/infinidysk/commit/b200d6585cf6e79cc00bd7e5ba8f837d63a7bdf7))

## [2.0.0-beta.11](https://github.com/infinidysk/infinidysk/compare/v2.0.0-beta.10...v2.0.0-beta.11) (2026-11-23)


### Features

* **health:** repair damaged files with PAR2 and show progress ([#1932](https://github.com/infinidysk/infinidysk/issues/1932)) ([f295533](https://github.com/infinidysk/infinidysk/commit/f295533fb7a5913710825e8327226ec4f4d1e9cc))
* **par2:** reconstruct and retain verified repair articles ([#1930](https://github.com/infinidysk/infinidysk/issues/1930)) ([442e586](https://github.com/infinidysk/infinidysk/commit/442e5865234e341165ddd340a26d360fe6061a19))
* **queue:** reconstruct damaged sources and serve repaired bytes ([#1931](https://github.com/infinidysk/infinidysk/issues/1931)) ([f9fa64d](https://github.com/infinidysk/infinidysk/commit/f9fa64d5f3b635a4d0402073f44d9347805b7971))
* **ui:** add dismissible GitHub star notice ([#1944](https://github.com/infinidysk/infinidysk/issues/1944)) ([b808f34](https://github.com/infinidysk/infinidysk/commit/b808f345c625305b978eb4c06492c28253d37251))
* **webdav:** let remote rclone mounts see library changes before their cache expires ([#1946](https://github.com/infinidysk/infinidysk/issues/1946)) ([e86be34](https://github.com/infinidysk/infinidysk/commit/e86be34153418790d540c724a671913b881fb16b))


### Bug Fixes

* **deps:** Bump jiff from 0.2.46 to 1.0.1 ([#1953](https://github.com/infinidysk/infinidysk/issues/1953)) ([d7be5de](https://github.com/infinidysk/infinidysk/commit/d7be5dea9afc974e9e9c07846fe78a6c7a02c0a3))
* **deps:** Bump nix from 0.31.3 to 0.32.0 ([#1945](https://github.com/infinidysk/infinidysk/issues/1945)) ([bfe39f0](https://github.com/infinidysk/infinidysk/commit/bfe39f0315a1dffec0eb521ae0741ba7cc3bdbb9))
* **deps:** Bump the cargo-minor-patch group across 1 directory with 4 updates ([#1941](https://github.com/infinidysk/infinidysk/issues/1941)) ([381efaf](https://github.com/infinidysk/infinidysk/commit/381efaff0df9cc6f4a1dc65503020f20da13a65e))
* **deps:** Bump the cargo-minor-patch group with 3 updates ([#1952](https://github.com/infinidysk/infinidysk/issues/1952)) ([b3c10d0](https://github.com/infinidysk/infinidysk/commit/b3c10d008deba993956cd424621db6548efeede9))
* **deps:** Bump the npm-minor-patch group in /ui with 2 updates ([#1940](https://github.com/infinidysk/infinidysk/issues/1940)) ([2de00c3](https://github.com/infinidysk/infinidysk/commit/2de00c3ec4ebf141ea6c52a77a121f8eb4f1d83f))
* **deps:** Bump the npm-minor-patch group in /ui with 3 updates ([#1950](https://github.com/infinidysk/infinidysk/issues/1950)) ([ceb9ad7](https://github.com/infinidysk/infinidysk/commit/ceb9ad7cbe82d224b285fb31a8eb5083061a36c6))
* **deps:** update libsqlite3-sys and remove its advisory waiver ([#1959](https://github.com/infinidysk/infinidysk/issues/1959)) ([6467f00](https://github.com/infinidysk/infinidysk/commit/6467f002ba063d507d62ca52f873834eeab4042f))
* **health:** stop a backlog of new files from delaying repairs of broken files ([#1938](https://github.com/infinidysk/infinidysk/issues/1938)) ([971099b](https://github.com/infinidysk/infinidysk/commit/971099bc4a0a3f59bb7df883ba6e6dd5a1134add))
* **mount:** use infinidysk-fuse 0.11.0 for bounded unmount ([#1958](https://github.com/infinidysk/infinidysk/issues/1958)) ([2d11474](https://github.com/infinidysk/infinidysk/commit/2d11474b250ea184df7fd7f96d066322a093ac45))
* **nntp:** keep idle provider connections quiet and close them cleanly ([#1961](https://github.com/infinidysk/infinidysk/issues/1961)) ([92545c9](https://github.com/infinidysk/infinidysk/commit/92545c92fbfe89b96f389ecc818084becee45b2f))
* **ui:** summarize Arr queue issues per Arr on the queue page ([#1943](https://github.com/infinidysk/infinidysk/issues/1943)) ([ff8937b](https://github.com/infinidysk/infinidysk/commit/ff8937b7fcf2e9e5b5fd746b182d08b1a117ecb0)), closes [#1928](https://github.com/infinidysk/infinidysk/issues/1928)


### Performance Improvements

* **stream:** let users release unused Linux memory after playback ([#1957](https://github.com/infinidysk/infinidysk/issues/1957)) ([c28389d](https://github.com/infinidysk/infinidysk/commit/c28389d1ff0b14817d376963f4ac43af957870a7))

## [2.0.0-beta.10](https://github.com/infinidysk/infinidysk/compare/v2.0.0-beta.9...v2.0.0-beta.10) (2026-11-17)


### Features

* **mount:** traces and support packs show where playback start-up time goes ([#1923](https://github.com/infinidysk/infinidysk/issues/1923)) ([53ba6cc](https://github.com/infinidysk/infinidysk/commit/53ba6cc5a2b85afa898ae3902f04ce89186c8d22))


### Bug Fixes

* **deps:** Bump the cargo-minor-patch group with 2 updates ([#1922](https://github.com/infinidysk/infinidysk/issues/1922)) ([60f2744](https://github.com/infinidysk/infinidysk/commit/60f274471dded75fe5b62e0f24ef2207031cbb04))
* **deps:** Bump the cargo-minor-patch group with 3 updates ([#1936](https://github.com/infinidysk/infinidysk/issues/1936)) ([1ff92fd](https://github.com/infinidysk/infinidysk/commit/1ff92fd84d54d693856f265b9060861857c5c732))
* **deps:** Bump the npm-minor-patch group in /ui with 6 updates ([#1935](https://github.com/infinidysk/infinidysk/issues/1935)) ([7156d0c](https://github.com/infinidysk/infinidysk/commit/7156d0c6c55947ed0d400e3e40f6571d41ea8887))
* **health:** search again when an accepted replacement fails while hidden ([#1927](https://github.com/infinidysk/infinidysk/issues/1927)) ([b07e7a7](https://github.com/infinidysk/infinidysk/commit/b07e7a79e0de802de92a4e93a776196fb58be4ad)), closes [#1926](https://github.com/infinidysk/infinidysk/issues/1926)
* **health:** skip media analysis requests for deleted files ([#1916](https://github.com/infinidysk/infinidysk/issues/1916)) ([a5b33db](https://github.com/infinidysk/infinidysk/commit/a5b33db6fafd2c34d7f2eca1e9b531b6ce871faa))
* **import:** checking the library no longer freezes the app ([#1934](https://github.com/infinidysk/infinidysk/issues/1934)) ([3f69590](https://github.com/infinidysk/infinidysk/commit/3f6959002ba7619fa2b9d1b4369de30b6f85cd6c))
* **stream:** reuse metadata scan data for library scans and playback ([#1914](https://github.com/infinidysk/infinidysk/issues/1914)) ([a248440](https://github.com/infinidysk/infinidysk/commit/a248440504a84c6d4a8dea2daff074b17320b1fa))

## [2.0.0-beta.9](https://github.com/infinidysk/infinidysk/compare/v2.0.0-beta.8...v2.0.0-beta.9) (2026-11-13)


### ⚠ BREAKING CHANGES

* **health:** health.check_percent no longer controls imports. health.import_check_percent defaults to 5; set it to your previous percentage to retain the same import depth, or to 100 to retain full import checks and the first-check handoff.

### Features

* **api:** inspect what an NZB contains without importing it ([#1904](https://github.com/infinidysk/infinidysk/issues/1904)) ([5a88f28](https://github.com/infinidysk/infinidysk/commit/5a88f28ac26fbee8659e20fd3af1e8fbcf21db2d))
* **api:** report memory.stat kinds, swap, /proc/self/status and raw segment-cache size in live resources ([#1902](https://github.com/infinidysk/infinidysk/issues/1902)) ([d300178](https://github.com/infinidysk/infinidysk/commit/d3001788c30b7b37c088c63a58fde21d6b88a73e))
* **health:** separate the import sample from the health sample ([#1901](https://github.com/infinidysk/infinidysk/issues/1901)) ([27b3a20](https://github.com/infinidysk/infinidysk/commit/27b3a206616b54dafea487b9739170ba5ae8522a)), closes [#1864](https://github.com/infinidysk/infinidysk/issues/1864)


### Bug Fixes

* **health:** forget the streaks of deleted files ([#1905](https://github.com/infinidysk/infinidysk/issues/1905)) ([4e1b17a](https://github.com/infinidysk/infinidysk/commit/4e1b17a50a2325beca21439b8f62af52b7c1564c))
* **mount:** the FUSE mount keeps serving after kernel errors and cleans up when it stops ([#1913](https://github.com/infinidysk/infinidysk/issues/1913)) ([2d28588](https://github.com/infinidysk/infinidysk/commit/2d2858837d778cd524c380cd2f8d964f4d9d8550))
* **nntp:** look up a provider's address once when opening many connections ([#1899](https://github.com/infinidysk/infinidysk/issues/1899)) ([f71df83](https://github.com/infinidysk/infinidysk/commit/f71df8362eb8481acee36d2598e769aeb0c3c1c2))
* **stream:** turning off the memory cache always empties it ([#1906](https://github.com/infinidysk/infinidysk/issues/1906)) ([419024b](https://github.com/infinidysk/infinidysk/commit/419024bc6b9817301c31bbb4cc044d48374dd5ad))


### Performance Improvements

* **health:** probe segments without cloning the file's list ([#1908](https://github.com/infinidysk/infinidysk/issues/1908)) ([72b2118](https://github.com/infinidysk/infinidysk/commit/72b211860c8f76ba4886d22f191c44b83fdbc46e))
* **queue:** take an uploaded NZB without copying it ([#1910](https://github.com/infinidysk/infinidysk/issues/1910)) ([1ebecc8](https://github.com/infinidysk/infinidysk/commit/1ebecc81ec59b44c2e1d3a311cf54ba3ddb3c66e))
* **queue:** use less memory while an NZB with many files imports ([#1907](https://github.com/infinidysk/infinidysk/issues/1907)) ([8833c5d](https://github.com/infinidysk/infinidysk/commit/8833c5dbbb7810b84d38fec349402e71c569dddc))
* **stream:** skip the progress channel of strict reads ([#1909](https://github.com/infinidysk/infinidysk/issues/1909)) ([73258be](https://github.com/infinidysk/infinidysk/commit/73258beec3360e96d76ba476f73d2a68524ffbd2))

## [2.0.0-beta.8](https://github.com/infinidysk/infinidysk/compare/v2.0.0-beta.7...v2.0.0-beta.8) (2026-11-11)


### Features

* **nntp:** 25 more providers to pick from when adding a server ([#1880](https://github.com/infinidysk/infinidysk/issues/1880)) ([0bd13e8](https://github.com/infinidysk/infinidysk/commit/0bd13e84efacfbafafffcf32b34fda42af8a9954))


### Bug Fixes

* **arr:** extend whole-library request timeouts to three minutes ([#1896](https://github.com/infinidysk/infinidysk/issues/1896)) ([6cd716a](https://github.com/infinidysk/infinidysk/commit/6cd716aec53d62b79f1bac4c29c173f648b8cd4a))
* **arr:** treat a connection the Arr drops mid-request as transient ([#1890](https://github.com/infinidysk/infinidysk/issues/1890)) ([766acc2](https://github.com/infinidysk/infinidysk/commit/766acc2d3aecb8a4ca50cc2e8f3654b188cb31b0))
* **nntp:** brief connection failures no longer shrink the provider pool ([#1883](https://github.com/infinidysk/infinidysk/issues/1883)) ([b77a82f](https://github.com/infinidysk/infinidysk/commit/b77a82f78d189065ff6ef8cc638abf291e59723e))
* **nntp:** report stalled provider connections accurately and bound login time ([#1887](https://github.com/infinidysk/infinidysk/issues/1887)) ([d1bb0af](https://github.com/infinidysk/infinidysk/commit/d1bb0afe99bf5a6d9f920e88ac2d8f4a23760e16))
* **nntp:** retry on a new connection when the server ends the session with 400 ([#1889](https://github.com/infinidysk/infinidysk/issues/1889)) ([6874a08](https://github.com/infinidysk/infinidysk/commit/6874a08c44adff6ec2a26e68f786f85366daf387))
* **nntp:** try another provider address when one does not answer ([#1891](https://github.com/infinidysk/infinidysk/issues/1891)) ([4ab40fc](https://github.com/infinidysk/infinidysk/commit/4ab40fcb495c9936bb2b3a3b1e05fefcbc243ce7))
* **nntp:** validate article offsets after the full part header arrives ([#1886](https://github.com/infinidysk/infinidysk/issues/1886)) ([5ac1ab2](https://github.com/infinidysk/infinidysk/commit/5ac1ab2b9c5556b441e7cc117722032016a7a3e2))
* **stream:** fetch a segment again when its read-ahead failed before the reader needed it ([#1888](https://github.com/infinidysk/infinidysk/issues/1888)) ([159efcb](https://github.com/infinidysk/infinidysk/commit/159efcbb1768f0d50e4b06d8e92271314ade8459))
* **ui:** cleanup shows how many empty folders it removed, and cancel stops it ([#1884](https://github.com/infinidysk/infinidysk/issues/1884)) ([6c0f572](https://github.com/infinidysk/infinidysk/commit/6c0f572741163456d5533819e4e8babe87b98fa2))
* **ui:** provider outages show for their full length in every window, including All time ([#1885](https://github.com/infinidysk/infinidysk/issues/1885)) ([ba9fb1a](https://github.com/infinidysk/infinidysk/commit/ba9fb1a2204c7d26c492447a41826ffa49d9540e))
* **webdav:** log why a stream was cut short ([#1892](https://github.com/infinidysk/infinidysk/issues/1892)) ([78ed0b7](https://github.com/infinidysk/infinidysk/commit/78ed0b7c81dcdb8f42d7ba2d87648f8fa8dc3314))


### Performance Improvements

* **webdav:** faster streaming when segments do not line up with response chunks ([#1893](https://github.com/infinidysk/infinidysk/issues/1893)) ([c1f2b40](https://github.com/infinidysk/infinidysk/commit/c1f2b40d2ac4e2f7f3e1f1370221428c1573aacb))


### Reverts

* **webdav:** stream response bytes through the 256 KiB buffer again ([#1895](https://github.com/infinidysk/infinidysk/issues/1895)) ([2aef6a6](https://github.com/infinidysk/infinidysk/commit/2aef6a6bbc590963dc4ece3b45b9c5acc1fb328f))

## [2.0.0-beta.7](https://github.com/infinidysk/infinidysk/compare/v2.0.0-beta.6...v2.0.0-beta.7) (2026-11-10)


### Features

* **queue:** import NZBs that contain another NZB ([#1875](https://github.com/infinidysk/infinidysk/issues/1875)) ([db91586](https://github.com/infinidysk/infinidysk/commit/db915861fa075483721e9cf1fd7ef6983e7016c2))
* **ui:** remind you to remove 1.x data after the upgrade, with its estimated disk usage ([#1876](https://github.com/infinidysk/infinidysk/issues/1876)) ([eebad20](https://github.com/infinidysk/infinidysk/commit/eebad20e14e0e7739a50757a22e68000db5b99da))
* **ui:** the queue no longer shows failed imports older than a day unless you filter for them ([#1865](https://github.com/infinidysk/infinidysk/issues/1865)) ([2db9609](https://github.com/infinidysk/infinidysk/commit/2db96096a071f31edf0ce38ee0be21bd3175b30c))


### Bug Fixes

* **arr:** Radarr and other Arrs save the infinidysk webhook even when they cannot reach it yet ([#1861](https://github.com/infinidysk/infinidysk/issues/1861)) ([e3e0507](https://github.com/infinidysk/infinidysk/commit/e3e0507366d9e17abda275018644d3aa92f069f2))
* **deps:** Bump fuse3 from 0.9.0 to 0.10.0 ([#1873](https://github.com/infinidysk/infinidysk/issues/1873)) ([6ef351a](https://github.com/infinidysk/infinidysk/commit/6ef351a177ab9e950ddaf4e6e8229990c56cdcf5))
* **deps:** Bump the cargo-minor-patch group with 4 updates ([#1872](https://github.com/infinidysk/infinidysk/issues/1872)) ([fc62ad5](https://github.com/infinidysk/infinidysk/commit/fc62ad52f375ac8dd5773a977a171986c66d1cf3))
* **deps:** Bump the npm-minor-patch group in /ui with 4 updates ([#1869](https://github.com/infinidysk/infinidysk/issues/1869)) ([6bb8e3a](https://github.com/infinidysk/infinidysk/commit/6bb8e3a56d213f1a6e0364241e6a7b72b45e1136))
* **health:** hold the write permit only while health work writes ([#1868](https://github.com/infinidysk/infinidysk/issues/1868)) ([07a61e5](https://github.com/infinidysk/infinidysk/commit/07a61e5c2edf9b2009357f587b46fc7c841b1ee5))
* **health:** repairs follow the Arr's own search instead of always waiting two minutes ([#1867](https://github.com/infinidysk/infinidysk/issues/1867)) ([9b6ae7a](https://github.com/infinidysk/infinidysk/commit/9b6ae7a7758499d692d1181573784a83a5c40dec))
* **import:** measure a pending volume when a known size cannot fit its articles ([#1878](https://github.com/infinidysk/infinidysk/issues/1878)) ([180f9ab](https://github.com/infinidysk/infinidysk/commit/180f9abf1eddd581a6257da7a5e8ca021a19ea92))
* **import:** the import report shows progress instead of a silent console ([#1877](https://github.com/infinidysk/infinidysk/issues/1877)) ([b29bc25](https://github.com/infinidysk/infinidysk/commit/b29bc257bd0ecf55b025fc8027f74a4e41e963ea))
* **mount:** distinguish failed tuning writes from external tuning ([#1866](https://github.com/infinidysk/infinidysk/issues/1866)) ([3bee375](https://github.com/infinidysk/infinidysk/commit/3bee3758d2602bc8a003b93298c453550c114883))
* **ui:** clearer status and failure reasons on phones, and a missing-articles rate that reflects playback ([#1874](https://github.com/infinidysk/infinidysk/issues/1874)) ([6b6dcad](https://github.com/infinidysk/infinidysk/commit/6b6dcad9092a08f0a3792e879fd27e6737fd9b7d))

## [2.0.0-beta.6](https://github.com/infinidysk/infinidysk/compare/v2.0.0-beta.5...v2.0.0-beta.6) (2026-11-06)


### Features

* **db:** choose where infinidysk keeps its database and files ([#1858](https://github.com/infinidysk/infinidysk/issues/1858)) ([c1f6f93](https://github.com/infinidysk/infinidysk/commit/c1f6f936462bd2e2a003971ff67c88dd28e331fe))
* **ui:** the Queue link shows when a download needs you in the Arr ([#1849](https://github.com/infinidysk/infinidysk/issues/1849)) ([2c1a095](https://github.com/infinidysk/infinidysk/commit/2c1a0953d2aa2a3c06f1044a8255c07dad959b22))


### Bug Fixes

* **api:** link the update notice to the release notes of the newer tag ([#1860](https://github.com/infinidysk/infinidysk/issues/1860)) ([005812a](https://github.com/infinidysk/infinidysk/commit/005812a4248f4d5685257dd76dbb429181e4aff2))
* **ui:** open tabs no longer flood the server with refreshes during large cleanups ([#1850](https://github.com/infinidysk/infinidysk/issues/1850)) ([ae1b19c](https://github.com/infinidysk/infinidysk/commit/ae1b19ca39a4d3abddc81484a7fadd74177393c5))


### Performance Improvements

* **db:** index the health summary count ([#1851](https://github.com/infinidysk/infinidysk/issues/1851)) ([ca5c4d0](https://github.com/infinidysk/infinidysk/commit/ca5c4d03437eb343890301a542ec8d17d3932675))
* **queue:** imports into large categories no longer read every existing folder ([#1856](https://github.com/infinidysk/infinidysk/issues/1856)) ([3402409](https://github.com/infinidysk/infinidysk/commit/340240947b71cd7f5c99e8fb5fd66dfa8c1b4e88))


### Build System

* publish Linux binary archives with each release ([#1859](https://github.com/infinidysk/infinidysk/issues/1859)) ([cdedc4b](https://github.com/infinidysk/infinidysk/commit/cdedc4b4deb7fef5abed4b15c907cddda8870759))

## [2.0.0-beta.5](https://github.com/infinidysk/infinidysk/compare/v2.0.0-beta.4...v2.0.0-beta.5) (2026-11-06)


### Features

* **api:** better Lidarr support: more audio formats, faster cleanup after album deletes, and a tagging warning ([#1838](https://github.com/infinidysk/infinidysk/issues/1838)) ([e138a06](https://github.com/infinidysk/infinidysk/commit/e138a062aa1df9f9a85a0aaecf532a2e060fbc98))
* **arr:** support Sonarr v5 ([#1833](https://github.com/infinidysk/infinidysk/issues/1833)) ([b743f54](https://github.com/infinidysk/infinidysk/commit/b743f544313a0ad447687c8bcd7a678abab56a63))
* **auth:** show your identity provider's name on the SSO sign-in button ([#1835](https://github.com/infinidysk/infinidysk/issues/1835)) ([1845fe8](https://github.com/infinidysk/infinidysk/commit/1845fe8182b8f084da671ca399a12bff028500d0))
* **mount:** turn off the built-in FUSE mount when you do not need it, without warnings ([#1841](https://github.com/infinidysk/infinidysk/issues/1841)) ([d721677](https://github.com/infinidysk/infinidysk/commit/d721677513bc8f0e23005450114a2a6f93ea7379))


### Bug Fixes

* **db:** cleanup runs on SQLite no longer stop when other work writes to the database ([#1840](https://github.com/infinidysk/infinidysk/issues/1840)) ([6d676ab](https://github.com/infinidysk/infinidysk/commit/6d676ab28a308139bcf8c3d12e3446c91fd11837))
* **db:** failed maintenance runs and API errors now say what the database reported ([#1839](https://github.com/infinidysk/infinidysk/issues/1839)) ([43ac7fd](https://github.com/infinidysk/infinidysk/commit/43ac7fd1f399ef79ae9032c01e4276ef487a3924))
* **deps:** Bump the npm-minor-patch group in /ui with 3 updates ([#1844](https://github.com/infinidysk/infinidysk/issues/1844)) ([ba17029](https://github.com/infinidysk/infinidysk/commit/ba17029c9e28fd63a39ec257dbbed551f71c31cb))
* **health:** broken files from an Arr that cannot repair them are kept for you instead of deleted ([#1837](https://github.com/infinidysk/infinidysk/issues/1837)) ([c3bd0ba](https://github.com/infinidysk/infinidysk/commit/c3bd0baf90b13846da6aca35e26f945b106385e4))

## [2.0.0-beta.4](https://github.com/infinidysk/infinidysk/compare/v2.0.0-beta.3...v2.0.0-beta.4) (2026-11-05)


### ⚠ BREAKING CHANGES

* **api:** infinidysk no longer starts while a Readarr Arr instance is configured. Before upgrading, remove Readarr instances or change them to Chaptarr in Settings > Arr instances. If already upgraded, start the previous version to do so, or override the list with INFINIDYSK__ARR_INSTANCES.

### Features

* **api:** support Chaptarr instead of the abandoned Readarr ([#1827](https://github.com/infinidysk/infinidysk/issues/1827)) ([24e55b5](https://github.com/infinidysk/infinidysk/commit/24e55b51b6843a7df13364c2a310d77cf36a999c))
* **nntp:** add the news-central.giganews.com server to the Giganews profile ([#1824](https://github.com/infinidysk/infinidysk/issues/1824)) ([028d6fb](https://github.com/infinidysk/infinidysk/commit/028d6fb3663d9a266396ecd39cf7cc17e94bb98d))
* **ui:** backups get their own settings page ([#1826](https://github.com/infinidysk/infinidysk/issues/1826)) ([343cd7f](https://github.com/infinidysk/infinidysk/commit/343cd7f3340c5a0b3320cdec91f65c8e6a54d058))


### Bug Fixes

* **health:** a provider outage no longer marks good files as damaged ([#1829](https://github.com/infinidysk/infinidysk/issues/1829)) ([e8963ed](https://github.com/infinidysk/infinidysk/commit/e8963edac9355be750a6073988403993cd3986a9))
* **health:** repairs no longer replace a newer file the Arr imported from another download ([#1832](https://github.com/infinidysk/infinidysk/issues/1832)) ([107cabe](https://github.com/infinidysk/infinidysk/commit/107cabe2704dcb0ad23e703c4a36fc816ed64b57))
* **mount:** keep files referenced by legacy library links ([#1828](https://github.com/infinidysk/infinidysk/issues/1828)) ([4e1c914](https://github.com/infinidysk/infinidysk/commit/4e1c914b7ad927bbf205126199ff9955981ef2bc))
* **ui:** stalls on the overview count only pauses a viewer would notice ([#1830](https://github.com/infinidysk/infinidysk/issues/1830)) ([317497d](https://github.com/infinidysk/infinidysk/commit/317497d5cc93c013315f95b24172db5f271533e5))
* **webdav:** completed downloads no longer reappear right after an Arr import deletes them ([#1821](https://github.com/infinidysk/infinidysk/issues/1821)) ([41fb2f0](https://github.com/infinidysk/infinidysk/commit/41fb2f0d1878b80a2197dafe332e0d7a11a4bdf4))

## [2.0.0-beta.3](https://github.com/infinidysk/infinidysk/compare/v2.0.0-beta.2...v2.0.0-beta.3) (2026-11-05)


### Features

* **auth:** sign in with single sign-on (OIDC), carried over from 1.x ([#1812](https://github.com/infinidysk/infinidysk/issues/1812)) ([4fc3b6a](https://github.com/infinidysk/infinidysk/commit/4fc3b6a4e834c478313466e1af95aa9bbf0b7350))
* **import:** upgrade 1.x installs that keep their data in PostgreSQL ([#1815](https://github.com/infinidysk/infinidysk/issues/1815)) ([6ee6cbf](https://github.com/infinidysk/infinidysk/commit/6ee6cbfc686a4be55d4f04afcc4ce74af634d35a))


### Bug Fixes

* **arr:** skip the automatic-search wait when no release was blocklisted ([#1817](https://github.com/infinidysk/infinidysk/issues/1817)) ([23be919](https://github.com/infinidysk/infinidysk/commit/23be9194448dbb028bee7cb4c21378f2357610c2))
* **ui:** memory overview no longer counts reclaimable kernel cache as app memory ([#1813](https://github.com/infinidysk/infinidysk/issues/1813)) ([d4f5daf](https://github.com/infinidysk/infinidysk/commit/d4f5daf5991447d2726a5b22d9232c5d9c265c94))
* **ui:** season packs no longer repeat the same Arr import message per episode ([#1811](https://github.com/infinidysk/infinidysk/issues/1811)) ([c141857](https://github.com/infinidysk/infinidysk/commit/c1418571699a19c0ac9c60c2b60ba3353aa24c25))

## [2.0.0-beta.2](https://github.com/infinidysk/infinidysk/compare/v2.0.0-beta.1...v2.0.0-beta.2) (2026-11-04)


### Features

* **db:** back up your database nightly and restore it from the Maintenance page ([#1809](https://github.com/infinidysk/infinidysk/issues/1809)) ([0c40be7](https://github.com/infinidysk/infinidysk/commit/0c40be7d06360f75e2bca544b940744212ea6357))
* **db:** move from SQLite to PostgreSQL from the settings page ([#1807](https://github.com/infinidysk/infinidysk/issues/1807)) ([20a87fb](https://github.com/infinidysk/infinidysk/commit/20a87fbbb770026a549acd335c350ce01cb353c6))
* **mount:** read history shows which app started ffmpeg or ffprobe ([#1791](https://github.com/infinidysk/infinidysk/issues/1791)) ([25e114a](https://github.com/infinidysk/infinidysk/commit/25e114ac59e4738f9594a30c4ccb30d98d945817))
* **ui:** overview activity shows download speed by workload as bars ([#1810](https://github.com/infinidysk/infinidysk/issues/1810)) ([dfa8146](https://github.com/infinidysk/infinidysk/commit/dfa81468bc7504bea4c00f7c3f4c3d83849ff93b))


### Bug Fixes

* **api:** an unresponsive STRM folder no longer freezes settings and the SAB API ([#1795](https://github.com/infinidysk/infinidysk/issues/1795)) ([a7eb784](https://github.com/infinidysk/infinidysk/commit/a7eb784e4e39b7db6850817a00bac2ef3b2b1332))
* **api:** Arrs that start after InfiniDysk now connect without a restart ([#1806](https://github.com/infinidysk/infinidysk/issues/1806)) ([ba4972f](https://github.com/infinidysk/infinidysk/commit/ba4972f6a813f765cb49847098e489644735b9d9))
* **archive:** malformed 7z headers can no longer hang or exhaust memory during import ([#1794](https://github.com/infinidysk/infinidysk/issues/1794)) ([7091745](https://github.com/infinidysk/infinidysk/commit/7091745063ffba6feb7826191f9fea16a219be54))
* **arr:** files imported by a second Arr are no longer deleted by cleanup of the first ([#1802](https://github.com/infinidysk/infinidysk/issues/1802)) ([3464a0c](https://github.com/infinidysk/infinidysk/commit/3464a0c14d3f0187e113c962b132e267c42ec5de))
* **import:** migrate large legacy metadata without size-based skips ([#1797](https://github.com/infinidysk/infinidysk/issues/1797)) ([29f8e2f](https://github.com/infinidysk/infinidysk/commit/29f8e2f4b9eb83f4cfc41fc739b1e853321a9534))
* **import:** migration no longer follows symlinks out of the old config folder ([#1796](https://github.com/infinidysk/infinidysk/issues/1796)) ([a877923](https://github.com/infinidysk/infinidysk/commit/a877923a8bb0cbaacf7f71662bd1f8bd4747c6bf))
* **import:** reject Arr paths that climb out of a library folder ([#1800](https://github.com/infinidysk/infinidysk/issues/1800)) ([fe058ed](https://github.com/infinidysk/infinidysk/commit/fe058edfa5dcd20dc2b98ce2bce766d2ba54d053))
* **import:** upgrading from 1.x shows progress while it checks your library instead of looking stuck ([#1799](https://github.com/infinidysk/infinidysk/issues/1799)) ([53bd352](https://github.com/infinidysk/infinidysk/commit/53bd3524485eed2339fe61669eb0985066f356d0))
* **nntp:** fail over on articles that end before their announced size ([#1805](https://github.com/infinidysk/infinidysk/issues/1805)) ([27ce044](https://github.com/infinidysk/infinidysk/commit/27ce0448d4b6a27f4ffe990dadf2b195c29d72e5))
* **par2:** index large PAR2 sets without quadratic lookups ([#1801](https://github.com/infinidysk/infinidysk/issues/1801)) ([8c1fdff](https://github.com/infinidysk/infinidysk/commit/8c1fdff880d8693bb1b4081580587aa209794f67))
* **queue:** bound outstanding import tasks ([#1803](https://github.com/infinidysk/infinidysk/issues/1803)) ([1155315](https://github.com/infinidysk/infinidysk/commit/11553154af8a75c533527c85a6679078115a780c))
* **queue:** limit concurrent archive key derivations ([#1804](https://github.com/infinidysk/infinidysk/issues/1804)) ([6073369](https://github.com/infinidysk/infinidysk/commit/607336974219104987752825e99fd17ba9c6ae4a))
* **queue:** STRM and library files are no longer written through symlinked subfolders ([#1798](https://github.com/infinidysk/infinidysk/issues/1798)) ([b030f90](https://github.com/infinidysk/infinidysk/commit/b030f9001a1bccd85ad223533ee7c6cd10753117))
* **queue:** STRM cleanup and writes no longer follow planted paths out of the STRM folder ([#1793](https://github.com/infinidysk/infinidysk/issues/1793)) ([ce0868e](https://github.com/infinidysk/infinidysk/commit/ce0868e4175c58dba3a9611d462847938482324d))

## [2.0.0-beta.1](https://github.com/infinidysk/infinidysk/compare/v2.0.0-alpha.17...v2.0.0-beta.1) (2026-11-03)

### Beta

* InfiniDysk 2.0 is now in beta. It is a rewrite in Rust: one native binary with the server, the web UI and a built-in FUSE mount. It speaks the same SABnzbd API and serves the same WebDAV paths as 1.x, so Arr apps and media servers see no difference ([What's new in 2.x](https://www.infinidysk.com/v2/whats-new/))
* The image is ghcr.io/infinidysk/infinidysk-next:v2.0.0-beta.1 for Linux x64 and arm64. The edge tag is always the newest 2.x release; there is no latest tag until 2.0.0 ([Run with Docker](https://www.infinidysk.com/v2/install/docker/))

### Upgrading from 1.x

* Moving from 1.x to 2.x is a breaking change with manual steps: copy your config, run the import, and replace the rclone sidecar with the built-in mount. Changing the image name alone is not an upgrade ([Before you upgrade](https://www.infinidysk.com/v2/upgrade/))
* Some 1.x features are not in 2.x yet ([Feature comparison](https://www.infinidysk.com/v2/whats-new/#feature-comparison))
* 1.x continues on the v1 branch with bug fixes only and keeps the ghcr.io/infinidysk/infinidysk image and all its tags ([Looking for 1.x?](https://github.com/infinidysk/infinidysk#looking-for-1x))

### Other changes

* **ui:** update @tanstack/react-query, fast-uri, qs and systeminformation

### Reporting problems

* Open a GitHub issue (the bug form asks which version you run) or ask on Discord ([Reporting a bug](https://www.infinidysk.com/v2/help/reporting/))

## 2.0.0-alpha.17 (2026-11-02)


### Bug Fixes

* **stream:** keep disk cache writes the startup scan used to delete
* **stream:** keep reading the disk cache after its directory link changes
* **stream:** stop a reopened disk cache deleting writes still in progress

## 2.0.0-alpha.16 (2026-11-02)


### Features

* **docker:** containers report healthy only once the mount and database are ready


### Bug Fixes

* **ui:** ignore extension scripts when checking for updates
* **ui:** keep activity visible beside large spikes
* **ui:** keep the read position bar at a fixed width
* **ui:** show playback in green and health checks in blue on the activity graph

## 2.0.0-alpha.15 (2026-11-01)


### Features

* **api:** check provider logins and report each provider's connection state
* **api:** search and filter health and import history
* **health:** repair through Lidarr and Whisparr
* **ui:** explain each health state on the Health page
* **ui:** search and filter import and health history
* **ui:** show which providers serve each read in progress
* **ui:** test provider connections and show their state


### Bug Fixes

* **deps:** bump the cargo-minor-patch group with 3 updates
* **health:** check ebooks instead of ignoring them
* **import:** check imported files with recorded misses right away
* **ui:** align overview read rows and drop the activity chart's y-axis
* **ui:** bigger tap targets for slider thumbs, Advanced settings and inline links
* **ui:** call the stats library card Library and make provider settings a button
* **ui:** clearer provider name and Arr download-client hints
* **ui:** fill the system card grid and give the mount path room on phones
* **ui:** full-width editor sheets on phones and an explicit provider pick
* **ui:** name 1.x STRM links plainly and hide the notice when unused
* **ui:** one split button to start read traces
* **ui:** readable maintenance errors, relative run times and why Run now is off
* **ui:** show a dash for empty explorer cells and explain a missing import time
* **ui:** show provider misses as warnings on stats
* **ui:** show which performance settings the environment sets
* **ui:** stop the update banner from reloading every page
* **ui:** tidy phone layouts on overview, providers and explorer
* **ui:** type delete to run unlinked-file removal by hand

## 2.0.0-alpha.14 (2026-11-01)


### Features

* **ui:** show disk cache use and health on the System page
* **ui:** show release notes from the System page


### Bug Fixes

* **api:** let empty folders of categories no longer offered be removed
* **ui:** color the wordmark on the sign-in and setup screens
* **ui:** keep unsaved settings when saved settings change underneath
* **ui:** reload open tabs onto a new version after an upgrade
* **ui:** show the release folder for obfuscated file names
* **ui:** tuck reader process ids behind an info tip

## 2.0.0-alpha.13 (2026-11-01)


### Features

* **import:** serve upgrade progress while importing C# data


### Bug Fixes

* **api:** check the public image registry for newer releases
* **import:** upgraded installs bring back files with an extra listed article
* **ui:** preserve the app when upgrade status refresh fails


### Performance Improvements

* **import:** reuse matching measured volume geometry

## 2.0.0-alpha.12 (2026-11-01)


### Bug Fixes

* **import:** upgrades carry over archive files with wrong sizes in their posts again
* **import:** upgrades no longer hide a missing article in archive volumes that match an earlier volume's size
* **stream:** hedge pending responses when the preferred provider has spare capacity

## 2.0.0-alpha.11 (2026-10-31)


### Bug Fixes

* **import:** restore more skipped upgrade files and correct log ownership

## 2.0.0-alpha.10 (2026-10-31)


### Features

* **health:** count a 100% import as the first health check
* **import:** note that WebDAV deletes stop working after upgrading from a writable C# setup
* **ui:** explain what the health sample size covers


### Bug Fixes

* **auth:** accept the admin username in any case, as 1.x did
* **queue:** posts with wrong yEnc file sizes now import, and upgrades bring back files they skipped

## 2.0.0-alpha.9 (2026-10-30)


### Features

* **api:** say which setting a validation error is about
* **ui:** add a Stats page and show what needs attention on Overview
* **ui:** color dysk in the sidebar wordmark
* **ui:** edit providers in a side sheet
* **ui:** lay settings out as grouped panels
* **ui:** manage Arr instances in a list and side sheet
* **ui:** merge Admin API and Authentication into Access
* **ui:** move Support to the System page
* **ui:** move the download speed limit to Performance
* **ui:** show connection details on WebDAV, Download client and Mount
* **ui:** split Library settings from Imports
* **ui:** switch experiments on and off in Settings
* **ui:** tidy provider row and header actions


### Bug Fixes

* **archive:** key RAR archives with the first 127 password characters
* **deps:** bump crc32fast
* **stream:** keep win-floor out of analysis reads
* **stream:** stop speculative fetches past bounded read ranges
* **ui:** fit explorer, queue and logs on phones; tidy stats and health empty states
* **ui:** fit tables on phones and follow the design system on queue, explorer, health, system and stats
* **ui:** fix settings copy and placeholders
* **ui:** format sizes the same way on Performance
* **ui:** give icon-only buttons tooltips and specific names
* **ui:** harden settings forms
* **ui:** keep text on the type scale
* **ui:** keep the live status in the sidebar footer
* **ui:** link the health-checks-off notice to health settings
* **ui:** make preset cards one radio group
* **ui:** make sign-in errors, focus and button contrast accessible
* **ui:** mobile menu scrolls and closes on every navigation
* **ui:** page titles, skip link and screen-reader labels in the shell
* **ui:** put the WebDAV password beside its label
* **ui:** readable warning and success text in light theme
* **ui:** rename Report 1970 file dates to Disable file timestamps
* **ui:** shorten settings hints
* **ui:** show maintenance run reasons
* **ui:** show recent reads ten at a time
* **ui:** show server validation errors on their field
* **ui:** show the provider speed test as a row button
* **ui:** use the Advanced settings toggle in Performance


### Performance Improvements

* **nntp:** add pipe-weight experiment that charges large articles more download slots
* **nntp:** charge large playback articles one download slot per MB
* **ui:** load app pages on demand so sign-in renders first

## 2.0.0-alpha.8 (2026-10-27)


### Features

* **mount:** optional 1970 file dates to match rclone --no-modtime mounts


### Bug Fixes

* **api:** show why an Arr rejected a request
* **mount:** answer GETATTR on an open file from its handle
* **mount:** keep the FUSE session at error when RUST_LOG is set
* **stream:** stream progress only for the two segments read next


### Performance Improvements

* **db:** skip the idle-connection ping before SQLite queries
* **mount:** read kernel requests without a blocking-pool hop when running as root
* **mount:** stop revalidating fixed directories every second
* **nntp:** share decoded bodies with the memory cache instead of copying them
* **queue:** parse PAR2 index articles once as they arrive
* reopen files without re-reading their metadata
* **stream:** skip a body copy on each disk cache write and hit

## 2.0.0-alpha.7 (2026-10-26)


### Features

* **ui:** show warm provider connections in the sidebar


### Bug Fixes

* **mount:** allow group members to unlink completed symlinks
* **mount:** stop FUSE reads stalling forever behind a busy-reader probe
* **nntp:** log what a provider replied when it sends an unexpected response
* **nntp:** retain connection headroom during background requests
* **queue:** group old-style RAR volumes past .r99 with their set
* **queue:** import files whose NZB lists a part twice
* **queue:** stop the article check at the first missing segment of a media file
* **queue:** time out STRM directory checks and writes during handoff
* **ui:** copy keys and stream links on plain-HTTP LAN addresses

## 2.0.0-alpha.6 (2026-10-25)


### Features

* **api:** warn when a read stalls and add stall details to live status
* **mount:** report the effective kernel FUSE limits and queue
* **nntp:** show what each busy provider connection is waiting for
* **stream:** show which stage each waiting read is stuck in
* **ui:** restart from settings to apply startup-only changes


### Bug Fixes

* **deps:** bump the cargo-minor-patch group with 2 updates
* **deps:** bump the npm-minor-patch group in /ui with 6 updates
* **deps:** update ctutils to 0.4.4 for RUSTSEC-2026-0385
* **import:** refuse C# installs older than v1.3.0 before reading their schema
* **stream:** never let a blocked read wait on the read-ahead budget
* **stream:** warn about misaligned segments once a minute per file
* **ui:** make settings usable on touch and guard unsaved changes


### Build System

* **deps:** bump rust-toolchain from 1.99.0 to 1.99.1

## 2.0.0-alpha.5 (2026-10-23)


### Features

* **health:** remove dead library links and have the Arr search again
* **health:** repair migrated files that have no download through the Arr that links them
* **ui:** mark service restarts in the logs
* **ui:** show queue and action-needed counts in the sidebar nav


### Bug Fixes

* **api:** record owners of earlier imports as soon as the Arr is reachable
* **health:** a renamed file no longer counts as replaced
* **health:** never delete a migrated file before its Arrs were asked
* **import:** bring back skipped migrated files the library still links to
* **import:** carry over migrated files whose C# segment list lacks an article
* **import:** find the Arr download of migrated files so broken ones get replaced
* **import:** keep broken migrated files for review instead of deleting them
* **import:** keep broken unowned files for review on installs already migrated from C#
* **import:** list every file the C# import left out
* **import:** recognise library links into the C# mount folder when the mount moved
* **mount:** keep out-of-order kernel reads from resetting the read-ahead
* **nntp:** an article the NZB never listed counts as missing
* **ui:** reword the setting for broken files not imported by an Arr
* **ui:** say nothing to reclaim when compacting a database is skipped
* **ui:** show the maintenance window in the server's time zone

## 2.0.0-alpha.4 (2026-10-23)


### Features

* **api:** remove unlinked files as a scheduled maintenance job
* **db:** compact the databases in the maintenance window
* **import:** carry over the C# unlinked-file cleanup schedule
* **import:** carry the C# download limit over
* **nntp:** cap total download speed from providers
* **ui:** download limit under Settings &gt; Network
* **ui:** explain stalls in the recent reads table
* **ui:** list Maintenance under System in settings
* **ui:** maintenance page with remove unlinked files
* **ui:** move live activity to the middle of the sidebar and shorten the version label


### Bug Fixes

* **api:** give maintenance schemas unique names and query paging params
* **db:** pause background writes while compacting the database
* **health:** catch articles that decode but belong to another part of the file
* **ui:** clearer maintenance job description and schedule toggle
* **ui:** connections in use never exceeds the connection limit


### Performance Improvements

* **db:** keep query planner statistics fresh
* **mount:** cap max playback read-ahead memory at 2000 MB
* **mount:** size preset read-ahead memory for 5, 10 and 20 streams


### Refactors

* **health:** call broken files no Arr imported "unowned"

## 2.0.0-alpha.3 (2026-10-22)


### Features

* **queue:** show import progress and time left


### Bug Fixes

* **health:** judge a segment by the message-id playback reads
* **mount:** serve modified times in whole seconds
* **queue:** blame the NZB, not the providers, when it lacks a file's first segment
* **queue:** fail NZBs that lack segments without downloading the whole file
* **queue:** import obfuscated RAR sets listed out of order
* **queue:** leave out an incomplete non-media RAR member instead of failing the job
* **queue:** wait out the retry backoff when a job's result cannot be written
* **sab:** accept the speedlimit command and ignore it
* **stream:** report a corrupt segment even after the reader streamed past it
* **ui:** keep the explorer video player inside its window


### Performance Improvements

* **queue:** parse, hash and compress NZBs off the async runtime

## 2.0.0-alpha.2 (2026-10-22)


### Bug Fixes

* **import:** read C# times in the container's time zone
* **stream:** hedge a slow last segment


### Performance Improvements

* **nntp:** send hedges only to idle connections
* **stream:** read 60 MB ahead by default

## 2.0.0-alpha.1 (2026-10-21)


### ⚠ BREAKING CHANGES

* **db:** databases created by earlier pre-releases no longer open. Back up the config directory (database, -wal and metrics files), then start with a new database.

### Features

* **api:** add DB-backed settings with an authoritative env overlay, catalog providers and arr instances
* **api:** add per-file read history, most-read files and workload split
* **api:** add provider speed test and pipeline auto-tune
* **api:** add public URL setting under network
* **api:** add read, import, health and cache trends and usage by app to the overview
* **api:** admin API with OpenAPI document and live settings
* **api:** discover which Arr download clients point at this installation
* **api:** download queued and finished NZBs and retry failed jobs from the queue page
* **api:** explorer API with signed player links
* **api:** export redacted traces for bug reports
* **api:** keep logs across restarts
* **api:** list rejected releases and report stuck counts on queued jobs
* **api:** live updates over server-sent events
* **api:** provider download quotas with monthly or block resets, and a timed speed test
* **api:** record usage metrics with live samples, overview history and Prometheus export
* **api:** report container CPU and memory in live metrics
* **api:** reveal stored API and download keys in settings
* **api:** richer overview metrics with per-provider series, records, catalogue and live minute totals
* **api:** run the server with the SAB API and WebDAV on one port, the queue worker and the FUSE mount
* **api:** toggle read tracing and download traces
* **api:** trust local network ranges as reverse proxies by default
* **api:** upload NZBs into a category through the admin API
* **archive:** add a sans-I/O RAR4/RAR5 header scanner that maps members to byte ranges
* **archive:** read 7z headers, including LZMA-encoded ones, and map stored members to byte ranges
* **arr:** clear stuck imports from Arr queues
* **arr:** reconcile owned files against each Arr's library daily
* **arr:** record owners of earlier imports from each Arr's history
* **arr:** register webhooks and delete items their Arr deleted
* **auth:** admin account with argon2id, signed session cookies and an admin API key
* **auth:** let sign-in be required always, off for local addresses, or off
* **core:** add item ids, file metadata and the versioned zstd blob format
* **db:** add SQLite and PostgreSQL storage for items, blobs and config
* **db:** add the metrics store with minute, hour and lifetime rollups
* **db:** broadcast queue, history and health changes
* **db:** health check schedule and results
* **db:** keep unreferenced NZBs for a retention window and prune old history
* **db:** list recent health check results
* **db:** paged, filtered file queries for the explorer
* **db:** query id shards, completed download dirs and remove queued jobs
* **db:** record which item each finished read was of
* **db:** squash migrations into one initial schema
* **db:** store queue and history
* **db:** store the single admin login in accounts
* **health:** analyze media with ffprobe and repair broken MP4 containers
* **health:** choose the check sample size with a slider
* **health:** find the Arr that imported a STRM handoff
* **health:** report playback damage, hide replaced files and retry with 503
* **health:** share a durable per-media search limit
* **health:** show the check schedule and link checked files to the explorer
* **health:** STAT health checks with Sonarr/Radarr repair
* **health:** two-strike checks, damage classification and Arr replacement
* **import:** accept C# admin and WebDAV passwords at the first sign-in
* **import:** carry a C# install's library, history and settings over on first boot
* **import:** carry C#'s STRM setup over and keep its STRM links playing
* **import:** convert the library when the import strategy, STRM key, public URL or mount changes
* **import:** keep Arrs waiting when the upgrade from C# fails
* **import:** map C# settings onto ours in the upgrade report
* **import:** report what importing a C# /config would carry over
* **mount:** log FUSE requests and mount lifecycle
* **mount:** mount the tree read-only over FUSE with remount backoff and kernel tuning
* **mount:** name FUSE readers by process, pid and uid/gid
* **nntp:** add community-maintained provider catalog compiled from providers/*.toml
* **nntp:** add Easyusenet and more provider servers to the catalog
* **nntp:** add implicit TLS, pipelined BODY and zero-copy streaming decode
* **nntp:** add missing provider servers to the catalog
* **nntp:** add pipelined per-provider connection pool with global download permits
* **nntp:** add pipelined STAT and a keepalive warm connection floor
* **nntp:** count breaker trips and provider rescues, trace reply latency and decode
* **nntp:** count provider requests and trace segment fetches
* **nntp:** fail over across providers with per-provider circuit breakers and connection-limit throttling
* **nntp:** fetch and decode yEnc article bodies over one connection
* **nntp:** let diagnostics take a provider exclusively and yield to playback
* **nntp:** log provider outages and connection limits once as warnings
* **nntp:** meter provider downloads and skip providers whose quota is used up
* **nntp:** open connections ahead of demand with prewarm
* **nntp:** route by provider priority levels and skip missed backbones
* **nntp:** skip providers that recently lacked an article
* **par2:** read PAR2 file descriptions and slice checksums from partial files and verify slices
* **queue:** count imports and health check results since start
* **queue:** expand stored archives nested inside archives
* **queue:** fail full disc releases in video categories
* **queue:** fail releases with missing or invalid media and enforce the owning Arr's media type
* **queue:** hand jobs off as STRM files in STRM mode
* **queue:** import and stream AES-encrypted RAR and 7z members
* **queue:** import queued NZBs into /content with PAR2 names, archive members and STAT sampling
* **queue:** import two jobs at once and drop results of jobs removed mid-import
* **queue:** name obfuscated files after their release folder
* **queue:** parse NZBs with SABnzbd's acceptance rules, including gzip and namespaced files
* **queue:** pause the queue or single jobs, configure concurrency and back off retries
* **queue:** requeue imports that stall and fail them on the third stall
* **queue:** return the queued job for a duplicate NZB and record refused NZBs as failed
* **queue:** store Windows-safe file and folder names
* **sab:** add NZBs by URL with mode=addurl
* **sab:** identify as SABnzbd when fetching NZBs
* **sab:** retry failed jobs from their stored NZB
* **sab:** serve the SABnzbd API for adding NZBs, queue and history
* **sab:** tell owning Arrs about finished jobs
* **stream:** add a shared segment cache and performance settings
* **stream:** add seekable segment reader with ordered prefetch
* **stream:** bound decoded bytes in flight with a shared in-order budget
* **stream:** fill missing MPEG-TS segments with null packets
* **stream:** stop playback past too much missing data
* **stream:** trace read-ahead window, connection queueing, hedge wins and drained replies
* **ui:** add a performance settings page
* **ui:** add Network settings with trusted proxies
* **ui:** add NZBs from the queue page with a chosen category
* **ui:** add provider and settings screens
* **ui:** add provider speed test and auto-tune pipeline actions
* **ui:** add sign-in requirement to Settings &gt; Authentication
* **ui:** add sign-in, queue, history and health screens
* **ui:** add Sportarr instances, move providers under settings as NNTP Providers and settings below system
* **ui:** add the overview dashboard, Prometheus toggle and trace export
* **ui:** chip input for download client categories
* **ui:** choose between symlinks and STRM files on the Imports page
* **ui:** collapse subtitle tracks into one media line
* **ui:** confirm the admin password during first-time setup
* **ui:** download a support pack from Settings &gt; Support
* **ui:** edit extra blocked filename patterns in import settings
* **ui:** filter the Explorer by encryption and show it in file details
* **ui:** group repeated reads of a file into one playback row
* **ui:** group settings into platform, automation and system sections and rename account to authentication
* **ui:** health monitoring settings, state filters and needs-attention list
* **ui:** hide system folders in the explorer tree behind a toggle
* **ui:** in-browser player with recovery and playback diagnostics
* **ui:** library explorer with tree, filters, details and removal preview
* **ui:** link completed queue jobs to their files in the explorer
* **ui:** list overview providers in failover order
* **ui:** mute release details after the year in item names
* **ui:** pause and resume the queue and jobs, set import concurrency
* **ui:** preview and follow library conversions from the Imports page
* **ui:** provider quota settings, usage bars, usage reset and timed test progress
* **ui:** redesign the overview dashboard with activity, provider, rescue, record and catalogue panels
* **ui:** replace the logo with a simpler vector mark
* **ui:** restyle with shadcn and the logo palette
* **ui:** rework overview layout, chart controls and stat hierarchy
* **ui:** say on the health page when routine checks are off
* **ui:** serve the embedded web UI
* **ui:** show container CPU and memory on the System page
* **ui:** show each Arr's SABnzbd clients and whether they point here
* **ui:** show history below the queue and drop the history page
* **ui:** show import errors in a details dialog and quiet queue rows
* **ui:** show media analysis and broken containers in the explorer
* **ui:** show mount status and recent logs
* **ui:** show shared backbones and failover order on the providers page
* **ui:** show streaming quality, provider tail latency, workload cost and read history
* **ui:** show the segment cache budget on the memory bar
* **ui:** show trends, usage by app, rejected releases, stall counts and import durations
* **ui:** show version and live activity in the sidebar
* **ui:** show when a newer build is available on main
* **ui:** split segment cache from app memory on the System page
* **ui:** split settings into a page per category
* **ui:** test an Arr connection from Settings &gt; Arr instances
* **ui:** trace reads and show where playback stalled
* **ui:** view the C# import report again from Settings &gt; Support
* **vfs:** list open reads and trace them on demand
* **vfs:** serve /content, /.ids, /completed-symlinks and /nzbs with multipart readers
* **webdav:** serve the tree over WebDAV and /view with ranges, Basic auth and NZB drop-in
* **webdav:** show the client address in read history
* **yenc:** add incremental decode that stops at yEnc control lines and the NNTP terminator
* **yenc:** add rapidyenc-backed yEnc decode, encode and CRC32 crate


### Bug Fixes

* **api:** check for newer releases instead of newer commits on main
* **api:** count only failures the caller sees as errors
* **api:** decimal performance presets that keep at least the previous byte budgets
* **api:** group read usage by the app's first word
* **api:** load library folders saved before they gained an Arr path
* **api:** no trailing dot on links converted from STRM files for extensionless items
* **api:** read the player filter of /reads from the query string
* **api:** say the server keeps no copy of a support pack
* **api:** start with defaults instead of failing on an out-of-range stored setting
* **api:** write the support pack generated_at as an RFC 3339 time
* **arr:** reconcile only after the first discovery found each Arr's clients
* **auth:** say the username or password is wrong when sign-in fails
* **db:** delete a job folder emptied through its subfolders
* **db:** delete job folders left empty when their last file is deleted
* **db:** keep metrics stores that fail migration and quarantine corrupt ones
* **deps:** update rustls to 0.23.46 for RUSTSEC-2026-0346..0349
* **deps:** update rustls-webpki and webpki-roots for distrusted CA advisories
* **health:** keep items when an Arr reports a file missing from disk
* **health:** keep repair owner lookup working after SAB history deletion
* **health:** never replace a file while it is being watched
* **health:** one failing file no longer stops health checks for the library
* **health:** repair migrated files whose download history is gone
* **import:** accept a library folder that holds the mount or STRM directory
* **import:** bring C# health checks scheduled years out within 90 days
* **import:** carry over C# downloads with an empty category or unknown size
* **import:** carry over C# quota usage and storage-group backbones
* **mount:** date fixed directories from server start instead of 1970
* **mount:** give fixed folders a constant date instead of server start
* **mount:** keep FUSE reads in order and survive panics and kills
* **mount:** let Arr apps import links from the FUSE mount
* **mount:** measure first byte from the first read, not from open
* **mount:** warn when FUSE readahead can't be raised in Docker
* **mount:** warn when the mount is not visible outside the container
* **nntp:** a STAT success no longer resets the breaker back-off
* **nntp:** count a dropped provider connection as one failure
* **nntp:** fail over to the next provider when a stream read times out
* **nntp:** fail over when a provider serves the wrong part of a post
* **nntp:** probe a tripped provider once its cooldown ends
* **nntp:** report unavailable rather than corrupt when a provider was skipped
* **nntp:** requests that finish after a trip no longer close the breaker
* **nntp:** stop hung new connections from stalling playback
* **nntp:** stream reads give up after 30 s without a download slot
* **queue:** cap each import at 16 provider requests across all steps
* **queue:** fail over when a provider serves the wrong article during import
* **queue:** one crashing import no longer stops the queue
* **queue:** rename every file of packs that carry one PAR2 set per file
* **sab:** create category folders up front so Arr path checks pass
* **sab:** match parameter and NZB file field names case-insensitively
* **stream:** keep disk cache recency across restarts
* **stream:** stamp body progress at arrival and allow per-reader experiment switches
* **ui:** align overview tile trends and show short read times in seconds
* **ui:** allow picking NZB files on iOS
* **ui:** clarify the read-ahead hint
* **ui:** drop decimals from overview activity totals
* **ui:** fit provider settings on mobile and name slider thumbs
* **ui:** fit the player to the window and warn about undecodable audio
* **ui:** focus the username field on the sign-in page
* **ui:** format sub-millisecond first bytes and single stalls in read history
* **ui:** give settings section headers their own tier
* **ui:** indent the orphan action under auto-repair
* **ui:** mute release details in overview file names
* **ui:** open the player on plain-HTTP LAN addresses
* **ui:** pluralize held reconciliation counts
* **ui:** put Add Arr instance at the top like Add provider
* **ui:** queue page no longer crashes when the default category is empty
* **ui:** rename the providers settings link to Providers
* **ui:** scroll a new Arr instance fully into view
* **ui:** scroll dialogs that are taller than the window
* **ui:** scroll to the file details card when it opens in Explorer
* **ui:** show an error with a reload button instead of a blank page
* **ui:** show sizes, speeds and tuning in decimal MB and GB
* **ui:** show the hostname, port, TLS and backbone a provider profile sets
* **ui:** show the orphan action only while auto-repair is on
* **ui:** stop asking to convert a library that needs no changes
* **ui:** stop library conversion buttons from saving settings
* **ui:** wrap page header actions on narrow screens


### Performance Improvements

* **db:** index job folders, NZB references and latest health checks
* **db:** keep an hourly provider-bytes summary for metrics records
* **db:** look up latest health only for the explorer page
* **db:** open the metrics store in the metrics task
* **mount:** raise FUSE background limits inside containers
* **nntp:** keep two connections warm to each primary provider
* **nntp:** serve waiting playback requests before imports and health
* **nntp:** spread requests across idle connections before pipelining
* **nntp:** stream decoded body chunks and skip requests cancelled while queued
* **nntp:** wait for a connecting slot instead of queueing behind a busy connection
* **sab:** filter and page history in SQL
* **stream:** cache bodies that arrive after their reader left
* **stream:** hedge slow head segments and warn on size mismatches
* **stream:** keep the previous segment so out-of-order reads do not reset prefetch
* **stream:** keep the read-ahead open when playback keeps pace with downloads
* **stream:** open the read-ahead window fully after the first segment
* **stream:** prewarm connections when a read window starts
* **stream:** serve the awaited segment as it arrives and open bounded ranges fully
* **stream:** stream every prefetched segment in as it arrives


### Refactors

* **health:** move the Arr client into an arr crate shared by all six profiles


### Build System

* **docker:** build the web UI into the image
* **docker:** include ffprobe in the runtime image
* **docker:** move the image and release builds to Ubuntu 26.04
* **docker:** ship the server as an ubuntu:24.04 image with FUSE support
* target glibc on Ubuntu 24.04 instead of musl
