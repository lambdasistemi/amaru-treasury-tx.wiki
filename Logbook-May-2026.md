# Logbook — May 2026

> **Week of May 4th** — The repo launched from zero and reached a working CLI in a single week. Spec, scaffolding, core library types (UTxO selection, ledger parsing, tx builders), release pipeline with Homebrew and Linux artifacts, and the first three complete wizard implementations (swap, disburse, withdraw) all shipped. By Friday the withdraw wizard was aggregating wallet UTxOs as fuel and transaction reports were being emitted.

## Monday 4th

### Repo bootstrap + foundational types (PV)

- Merged [chore: bootstrap repo #2][2]
- Merged [feat(spec): treasury transaction CLI #4][4]
- Merged [feat(plan): treasury transaction CLI plan #5][5]
- Merged [feat(tasks): task breakdown #6][6]
- Merged [feat(impl): scaffolding + foundational types #8][8]
- Merged [feat(impl): Constants, Metadata, Summary, Redeemer #11][11]
- Merged [feat(lib): Backend alias + N2C constructor + Validity #12][12]
- Merged [feat(lib): UtxoSelect with property tests #13][13]
- Merged [feat(lib): frozen pparams fixture #14][14]
- Merged [feat(lib): LedgerParse — Text to ledger types #15][15]
- Merged [feat(lib): Tx.Withdraw — first pure builder #16][16]

## Tuesday 5th

### Release pipeline + core builders (PV)

- Merged [feat(impl): Tx.Disburse + Tx.Swap (parity probe) #18][18]
- Merged [feat: frozen ChainContext fixture #19][19]
- Merged [feat(release): macOS Homebrew + Linux artifacts #21][21]
- Merged [feat(release): workflow_dispatch + artifacts #22][22]
- Merged [feat(release): Cabal bot release #26][26]
- Merged [feat(002): swap-wizard pipeline #28][28]
- Merged [feat(003): registry walk #31][31]
- Merged [fix(release): reuse only open release PRs #40][40]
- Merged [fix(docs): mermaid diagrams #41][41]

## Wednesday 6th

### Wizards + CI (PV)

- Merged [ci(release): package artifacts in nix #42][42]
- Merged [feat!: infer swap-wizard scope owner signer #43][43]
- Merged [ci(darwin): guard homebrew cleanup #48][48]
- Merged [ci(docs): isolate PR preview concurrency #49][49]
- Merged [ci(release): reuse dev-assets Darwin bundler #53][53]
- Opened [feat(004): disburse wizard #47][47]
- Opened [feat(005): unified intent JSON + tx-build #52][52]

## Thursday 7th

### Disburse + withdraw wizards (PV)

- Merged [feat(004): disburse wizard and unified tx-build integration #47][47]
- Merged [feat(005): unified intent JSON + tx-build subcommand #52][52]
- Merged [fix: probe tx-build N2C magic with LSQ #60][60]
- Merged [chore: repin dev-assets #62][62]
- Opened [feat(006): withdraw-wizard end-to-end #57][57]

## Friday 8th

### Withdraw wizard + swap fuel (PV)

- Merged [feat(006): withdraw-wizard end-to-end #57][57]
- Merged [feat(swap-wizard): aggregate wallet UTxOs as fuel #67][67]

## Saturday 9th

### Transaction reports (PV)

- Merged [fix(008): fund swap order overhead from treasury #69][69]
- Merged [Emit mechanical transaction reports #73][73]
- Opened [Quote-derived swap parameters #71][71]

## Sunday 10th

### Swap parameters + report render (PV)

- Merged [Quote-derived swap parameters #71][71]
- Merged [report-render subcommand #75][75]
- Merged [fix(swap-wizard): restore quote-derived pipe flow #76][76]

> **Week of May 11th** — Focus shifted to hardening the CLI surface and DevNet validation. Darwin CI was repaired, builder failures normalized, and the disburse flow completed end-to-end. Validity horizon logic was tied to chain data, attach/witness/submit commands shipped, and treasury-inspect was introduced as an observability subcommand. Vault-backed witness support and contingency-disburse renaming clarified the operational vocabulary for real treasury use.

## Monday 11th

### Darwin CI + disburse fixes (PV)

- Merged [ci(darwin): use shared Homebrew release action #54][54]
- Merged [fix(swap-wizard): require only fee slack from wallet #77][77]
- Merged [fix(tx-build): normalize builder failures #80][80]
- Merged [feat(disburse): complete unified disburse flow #81][81]

## Tuesday 12th

### Validity horizon + swap distribution (PV)

- Merged [feat: chain horizon governs validity slots #89][89]
- Merged [fix(091): distribute swap-order remainder; no dust outputs #92][92]

## Wednesday 13th

### Attach/submit CLI + release fixes (PV)

- Merged [fix(094): derive CoinGecko User-Agent from cabal version #96][96]
- Merged [fix(097): bundle CA store in Linux release artifacts #98][98]
- Merged [feat(095): attach-witness and submit CLI commands #101][101]
- Merged [fix(102): attach-witness accepts bare WitVKey #103][103]
- Opened [Prove DevNet withdrawal materialization #100][100]
- Opened [DevNet governance funding proof #93][93]

## Thursday 14th

### Treasury-inspect + order cancel (PV)

- Merged [fix(108): bare hex txid on submit stdout #111][111]
- Merged [feat(109): treasury-inspect subcommand #112][112]
- Merged [feat(110): derived ADA/USDM price source #114][114]
- Merged [feat(106): cardano-cli envelope filters #115][115]
- Merged [feat(116): add explicit SundaeSwap order cancel command #118][118]
- Merged [fix(109): UTF-8-safe treasury-inspect output #121][121]
- Merged [Add emergency top-up wizard command #123][123]

## Friday 15th

### Vault witness + contingency-disburse (PV)

- Merged [Prove DevNet withdrawal materialization #100][100]
- Merged [DevNet governance funding proof #93][93]
- Merged [Add swap-wizard all-ADA mode #130][130]
- Merged [feat(128): add vault-backed witness command #131][131]
- Merged [test(devnet): register sundaeswap readiness #133][133]
- Merged [Support addr_xsk vault imports #135][135]
- Merged [build: repin Cardano tx deps for Plutus language detection #138][138]
- Merged [fix(139): rename emergency-top-up → contingency-disburse #140][140]

## Saturday 16th

### tx-tools validation + DevNet recovery (PV)

- Merged [feat(cli): add --version flag and update-available banner #142][142]
- Merged [feat(tx-build): validate final transactions with tx-tools #143][143]
- Merged [DevNet registry initiator recovery #152][152]
- Merged [DevNet stake and reward setup recovery #153][153]
- Merged [DevNet governance and treasury withdrawal setup recovery #154][154]
- Opened [DevNet disburse action and beneficiary receipt proof #155][155]

## Sunday 17th

### DevNet disburse + supercommand flatten (PV)

- Merged [DevNet disburse action and beneficiary receipt proof #155][155]
- Merged [CLI: flatten devnet supercommand and add init intent encodings #162][162]
- Opened [feat(cli): registry-init-wizard #165][165]

> **Week of May 18th** — Bootstrap wizards for registry, stake-reward, and governance withdrawal initialization were built and validated end-to-end on DevNet. The transaction archive scaffold shipped alongside an operator Agent Skill, and by Thursday the full DevNet smoke test (bootstrap through disburse) was passing. The week extended into reorganize intent and real disbursement flows, setting up the mainnet push planned for the following week.

## Monday 18th

### Bootstrap wizards (PV)

- Merged [feat(cli): registry-init-wizard #165][165]
- Merged [feat(cli): stake-reward-init-wizard #168][168]
- Opened [feat(cli): governance-withdrawal-init-wizard #169][169]

## Tuesday 19th

### Governance wizard + devnet smoke (PV)

- Merged [feat(cli): governance-withdrawal-init-wizard #169][169]
- Opened [test(smoke): CLI DevNet bootstrap through disburse #171][171]

## Wednesday 20th

### Tx archive + operator skill (PV)

- Merged [feat(cli): fresh DevNet registry bootstrap mode #176][176]
- Merged [docs(skills): ship in-repo operator Agent Skill + AGENTS.md #181][181]
- Opened [transactions/: scaffold + submitted tx archive #177][177]

## Thursday 21st

### Reorganize intent + smoke (PV)

- Merged [test(smoke): CLI DevNet bootstrap through disburse #171][171]
- Merged [transactions/: scaffold + submitted tx archive #177][177]
- Merged [chore(deps): bump cardano-tx-tools past reward-state fix #192][192]
- Opened [feat(tx): reorganize intent + Build.Reorganize #190][190]

## Friday 22nd

### Real disbursements + reorganize (PV)

- Merged [feat(tx): real ReorganizeIntent + Build.Reorganize #190][190]
- Merged [feat(cli): reorganize-wizard parser scaffold #195][195]
- Merged [feat(disburse-wizard): IPFS-anchored rationale references #197][197]
- Merged [feat(tx): reorganize-wizard runner + DevNet guard #198][198]
- Merged [feat: --exclude-utxo flag for wizards #200][200]
- Merged [docs(constitution): Principle VIII — IPFS-anchored disbursement evidence #207][207]
- Merged [feat(smoke): live CLI reorganize through DevNet #208][208]
- Merged [feat(transactions): may 2026 network_compliance disburse-reference manifest #209][209]
- Merged [docs(constitution): Principle VIII v2 — payee+beneficiary model #211][211]
- Merged [fix(reorganize): Plutus phase-2 validation #214][214]
- Merged [fix(disburse-wizard): USDM leftover lovelace conservation #216][216]
- Merged [fix(reorganize-wizard): exclude script-deploy UTxOs #219][219]
- Merged [feat(reorganize-wizard): mainnet path — lift devnet-only guard #223][223]
- Merged [fix(disburse): observe USDM min-UTxO compensation #229][229]
- Merged [feat(tx-build): reorganize auto-batches #231][231]
- Merged [feat(transactions): May 2026 CAG/Cyber Castellum disburse #232][232]
- Merged [docs(constitution): Principle VIII v3 — NDA carve-out #236][236]
- Opened [End-to-end treasury-inspect dashboard #240][240]

## Saturday 23rd

### Treasury dashboard + Antithesis disburse (PV)

- Merged [End-to-end treasury-inspect dashboard #240][240]
- Merged [fix(239): drop redundant 'view on cardanoscan' row #252][252]
- Merged [feat(237): May 2026 Antithesis 400 000 USDM disburse #253][253]
- Merged [ci(deploy): publish image + SSH-deploy on main merge #257][257]
- Merged [ci(deploy): provide docker via nix #258][258]
- Merged [feat(259): swap wizard pure intent producer #261][261]
- Opened [feat(263): POST /v1/build/swap HTTP API #264][264]

## Sunday 24th

### HTTP API for all tx types (PV)

- Merged [feat(263): POST /v1/build/swap #264][264]
- Merged [feat(269): typed buildSwapTx + HTTP planning #270][270]
- Merged [fix(269): docker image — ship frontend assets #271][271]
- Merged [feat: /operate field highlight from server FailureTag #273][273]
- Merged [feat(277): typed buildDisburseTx + HTTP #278][278]
- Merged [feat: drop dev-host brand + add disburse rationale form #279][279]
- Merged [feat(280): typed buildReorganizeTx + HTTP #281][281]
- Opened [fix(280): reorganize mode — drop 'add a co-signer' constraint #282][282]

> **Week of May 25th** — The biggest week of May: the reorganize wizard went live on mainnet, real treasury disbursements executed (network compliance and CAG/Cyber Castellum), constitution Principle VIII (IPFS-anchored disbursement evidence) was ratified through three iterations, and the treasury-inspect dashboard shipped. The week closed with an HTTP API for all transaction types, a books management system, opt-env-conf configuration migration, and a full transaction audit history UI — an extraordinary run that took the tool from CLI to a web-deployed treasury operations platform.

## Monday 25th

### Books system + opt-env-conf (PV)

- Merged [fix(280): reorganize mode — drop 'add a co-signer' constraint #282][282]
- Merged [feat(267): /operate form books + /books management route #283][283]
- Merged [Slice 0: migrate configuration parsing to opt-env-conf #287][287]
- Merged [feat(288): /operate drafts book + auto-save #290][290]
- Merged [feat(289): treasury dashboard style + mobile UX overhaul #294][294]
- Merged [fix: preserve mixed treasury native assets #296][296]
- Opened [feat(284): constitution Principle IX — PureScript frontend #285][285]

## Tuesday 26th

### Constitution IX + polish (PV)

- Merged [feat(284): constitution Principle IX — PureScript frontend #285][285]
- Merged [feat(299): Playwright-driven UI review — a11y + topbar polish #300][300]
- Merged [fix(260): inspect JSON viewer — hairline row separator #301][301]
- Merged [fix(182): pre-flight witness --out parent dir #302][302]
- Merged [fix(233): reorganize-wizard --exclude-utxo applies to treasury #303][303]
- Opened [fix(179): swap-wizard refuses single-signer rosters #304][304]

## Wednesday 27th

### Swap single-signer guard (PV)

- Merged [fix(179): swap-wizard refuses single-signer rosters #304][304]

## Friday 29th

### History command (PV)

- Merged [feat(242): in-process indexer embed inside API #254][254]
- Merged [feat: history command via tx history indexer #305][305]

## Saturday 30th

### History HTTP API (PV)

- Merged [feat(api): expose indexed scope history over HTTP #306][306]
- Merged [feat(history): tx-detail by txid #307][307]
- Merged [feat(history): index inbound treasury funding #308][308]
- Merged [feat(history): filter history by role, asset, slot-range #309][309]

## Sunday 31st

### Transaction audit history UI (PV)

- Merged [webUI: tx audit history view #311][311]
- Merged [feat(api): expose indexer-backed serve reads #312][312]
- Merged [fix(history): decouple list filters from RDF #314][314]
- Merged [fix(history): skip RDF body emitter failures #317][317]
- Merged [fix(image): create writable /tmp for history RDF pipeline #318][318]
- Merged [fix(compose): tmpfs /tmp for history RDF pipeline #319][319]
- Merged [fix(api): add /audit to SPA fallback routes #321][321]
- Merged [fix(indexer): keep redeemer inbound payments #323][323]

[2]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/2
[4]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/4
[5]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/5
[6]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/6
[8]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/8
[11]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/11
[12]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/12
[13]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/13
[14]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/14
[15]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/15
[16]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/16
[18]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/18
[19]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/19
[21]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/21
[22]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/22
[26]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/26
[28]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/28
[31]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/31
[40]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/40
[41]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/41
[42]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/42
[43]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/43
[47]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/47
[48]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/48
[49]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/49
[52]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/52
[53]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/53
[54]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/54
[57]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/57
[60]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/60
[62]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/62
[67]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/67
[69]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/69
[71]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/71
[73]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/73
[75]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/75
[76]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/76
[77]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/77
[80]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/80
[81]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/81
[89]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/89
[92]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/92
[93]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/93
[96]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/96
[98]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/98
[100]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/100
[101]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/101
[103]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/103
[111]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/111
[112]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/112
[114]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/114
[115]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/115
[118]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/118
[121]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/121
[123]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/123
[130]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/130
[131]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/131
[133]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/133
[135]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/135
[138]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/138
[140]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/140
[142]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/142
[143]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/143
[152]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/152
[153]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/153
[154]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/154
[155]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/155
[162]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/162
[165]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/165
[168]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/168
[169]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/169
[171]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/171
[176]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/176
[177]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/177
[181]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/181
[190]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/190
[192]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/192
[195]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/195
[197]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/197
[198]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/198
[200]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/200
[207]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/207
[208]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/208
[209]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/209
[211]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/211
[214]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/214
[216]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/216
[219]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/219
[223]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/223
[229]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/229
[231]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/231
[232]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/232
[236]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/236
[240]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/240
[252]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/252
[253]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/253
[254]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/254
[257]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/257
[258]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/258
[261]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/261
[264]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/264
[270]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/270
[271]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/271
[273]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/273
[278]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/278
[279]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/279
[281]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/281
[282]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/282
[283]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/283
[285]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/285
[287]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/287
[290]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/290
[294]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/294
[296]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/296
[300]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/300
[301]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/301
[302]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/302
[303]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/303
[304]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/304
[305]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/305
[306]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/306
[307]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/307
[308]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/308
[309]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/309
[311]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/311
[312]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/312
[314]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/314
[317]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/317
[318]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/318
[319]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/319
[321]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/321
[323]: https://github.com/lambdasistemi/amaru-treasury-tx/pull/323
