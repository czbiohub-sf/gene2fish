# Changelog

## [0.14.5](https://github.com/czbiohub-sf/gene2fish/compare/v0.14.4...v0.14.5) (2026-12-21)


### Misc

* bump vite from 8.3.4 to 8.4.3 in /frontend ([#247](https://github.com/czbiohub-sf/gene2fish/issues/247)) ([bb06a68](https://github.com/czbiohub-sf/gene2fish/commit/bb06a68a22e719b64685261039d46159c101c82f))
* update 'stack' helm chart version for gene2fish prod ([#184](https://github.com/czbiohub-sf/gene2fish/issues/184)) ([f55168d](https://github.com/czbiohub-sf/gene2fish/commit/f55168d81360b4743f6ab4918541039f61a3c392))
* update 'stack' helm chart version for gene2fish rdev ([#185](https://github.com/czbiohub-sf/gene2fish/issues/185)) ([830d5c1](https://github.com/czbiohub-sf/gene2fish/commit/830d5c1486ab093013b25fcda0aa89243fadef39))
* update 'stack' helm chart version for gene2fish staging ([#183](https://github.com/czbiohub-sf/gene2fish/issues/183)) ([4503c3a](https://github.com/czbiohub-sf/gene2fish/commit/4503c3a8d0949183fdc2a014182e886e274f3c34))

## [0.14.4](https://github.com/czbiohub-sf/gene2fish/compare/v0.14.3...v0.14.4) (2026-11-04)


### Bug Fixes

* **image-proxy:** reject dot path segments with a 400 before the S3 lookup ([#209](https://github.com/czbiohub-sf/gene2fish/issues/209)) ([72dab51](https://github.com/czbiohub-sf/gene2fish/commit/72dab517f0b3518768a8c9e1a7238fb7e31ce0ea))

## [0.14.3](https://github.com/czbiohub-sf/gene2fish/compare/v0.14.2...v0.14.3) (2026-10-21)


### Bug Fixes

* **filters:** clear the gene columns too on "Clear all filters" ([#188](https://github.com/czbiohub-sf/gene2fish/issues/188)) ([2b25487](https://github.com/czbiohub-sf/gene2fish/commit/2b2548719df0c650c02b9763fac1f98ac77d5169))
* **images:** stop flushing still-mounted cells' queued image loads ([#186](https://github.com/czbiohub-sf/gene2fish/issues/186)) ([32bd97a](https://github.com/czbiohub-sf/gene2fish/commit/32bd97a1ce2d2870f8060d8167d7140c5766e7df))
* **ui:** always show the suggested-genes strip's horizontal scrollbar ([#187](https://github.com/czbiohub-sf/gene2fish/issues/187)) ([1443fc4](https://github.com/czbiohub-sf/gene2fish/commit/1443fc4420d5eb76eed5e2a2d965cdf356d2372c))

## [0.14.2](https://github.com/czbiohub-sf/gene2fish/compare/v0.14.1...v0.14.2) (2026-10-08)


### Bug Fixes

* **export:** credit Thisse, ZFIN and CC BY 4.0 in the PNG export ([#178](https://github.com/czbiohub-sf/gene2fish/issues/178)) ([b2d5d83](https://github.com/czbiohub-sf/gene2fish/commit/b2d5d8361b17845fd42c152051c69fcf78c4e70f))

## [0.14.1](https://github.com/czbiohub-sf/gene2fish/compare/v0.14.0...v0.14.1) (2026-10-07)


### Bug Fixes

* **image-proxy:** serve images only from the S3 mirror and hotlink ZFIN on a miss ([#174](https://github.com/czbiohub-sf/gene2fish/issues/174)) ([0ade02c](https://github.com/czbiohub-sf/gene2fish/commit/0ade02cdd094f0717e11b5da6291ad4f712bb017))
* **mirror:** seed the S3 mirror only from the ZFIN-provided Thisse package ([#175](https://github.com/czbiohub-sf/gene2fish/issues/175)) ([8f7a28a](https://github.com/czbiohub-sf/gene2fish/commit/8f7a28aa27565454e9cc0272c85fad28fb514dbf))


### Misc

* **infra:** retire the gene2fish nginx Ingress and oauth2-proxy ([#165](https://github.com/czbiohub-sf/gene2fish/issues/165)) ([bef64c1](https://github.com/czbiohub-sf/gene2fish/commit/bef64c12dfda056ae45895a0c2a6e9b544e02c77))

## [0.14.0](https://github.com/czbiohub-sf/gene2fish/compare/v0.13.1...v0.14.0) (2026-10-06)


### Features

* **infra:** flip gene2fish prod DNS to the Envoy Gateway ([#168](https://github.com/czbiohub-sf/gene2fish/issues/168)) ([80b37a5](https://github.com/czbiohub-sf/gene2fish/commit/80b37a50579676c099629f7968ad32ea5e0c05d2))
* **infra:** flip gene2fish staging DNS to the Envoy Gateway ([#160](https://github.com/czbiohub-sf/gene2fish/issues/160)) ([3575268](https://github.com/czbiohub-sf/gene2fish/commit/35752684e9ec0bc37cbdc83aa127d4d47fd6e533))


### Bug Fixes

* **anatomy:** ignore "not found" annotations and match substructures ([#166](https://github.com/czbiohub-sf/gene2fish/issues/166)) ([414dd92](https://github.com/czbiohub-sf/gene2fish/commit/414dd9242ac6728e283f9e5c269cbc64d2df4fff))


### Misc

* bump @sentry/react from 10.73.0 to 11.4.0 in /frontend ([#170](https://github.com/czbiohub-sf/gene2fish/issues/170)) ([bb3e0ba](https://github.com/czbiohub-sf/gene2fish/commit/bb3e0ba1f22cec7ca60e577125ba4002a1144458))
* bump boto3 from 1.43.67 to 1.43.108 ([#171](https://github.com/czbiohub-sf/gene2fish/issues/171)) ([db12eac](https://github.com/czbiohub-sf/gene2fish/commit/db12eacc9ba7ff03d7bce9b19b67778e1cd3a264))
* bump click from 8.4.2 to 8.5.0 ([#157](https://github.com/czbiohub-sf/gene2fish/issues/157)) ([37ea9fd](https://github.com/czbiohub-sf/gene2fish/commit/37ea9fd939e3f61bc7d40a64edf7f8e05be9307d))
* bump idna from 3.19 to 3.20 ([#164](https://github.com/czbiohub-sf/gene2fish/issues/164)) ([518ba17](https://github.com/czbiohub-sf/gene2fish/commit/518ba17975f2e96595e28a90d29870e806ce3a08))
* bump pandas from 3.0.5 to 3.0.6 ([#161](https://github.com/czbiohub-sf/gene2fish/issues/161)) ([1c0755a](https://github.com/czbiohub-sf/gene2fish/commit/1c0755aa8a0bcefe8cbebb8401d6a56698193af3))
* bump starlette from 1.6.0 to 1.7.0 ([#173](https://github.com/czbiohub-sf/gene2fish/issues/173)) ([2da46fa](https://github.com/czbiohub-sf/gene2fish/commit/2da46fad462a73adcadd3dbf6ae95753df7b1f86))
* bump vite from 8.2.2 to 8.3.1 in /frontend ([#172](https://github.com/czbiohub-sf/gene2fish/issues/172)) ([8bdc77e](https://github.com/czbiohub-sf/gene2fish/commit/8bdc77edab2c23cc46331f54a78681f008ab38b3))
* **infra:** bump the gene2fish stack chart to 2.59.0 ([#167](https://github.com/czbiohub-sf/gene2fish/issues/167)) ([be27e75](https://github.com/czbiohub-sf/gene2fish/commit/be27e75e7c60c9b0a14df3d71ddcda9b256229d5))

## [0.13.1](https://github.com/czbiohub-sf/gene2fish/compare/v0.13.0...v0.13.1) (2026-09-17)


### Misc

* bump @fontsource/jetbrains-mono from 5.2.8 to 5.3.0 in /frontend ([#88](https://github.com/czbiohub-sf/gene2fish/issues/88)) ([08942dd](https://github.com/czbiohub-sf/gene2fish/commit/08942dd889e339344673f1bf805e8e103c9077b3))
* bump @playwright/test from 1.60.0 to 1.63.0 in /frontend ([#146](https://github.com/czbiohub-sf/gene2fish/issues/146)) ([cafbf81](https://github.com/czbiohub-sf/gene2fish/commit/cafbf814d69d24cabb832337939d0356714a7c6a))
* bump @sentry/react from 10.70.0 to 10.73.0 in /frontend ([#145](https://github.com/czbiohub-sf/gene2fish/issues/145)) ([56e2980](https://github.com/czbiohub-sf/gene2fish/commit/56e2980cd3fb111673306ad3f6c94e72ed6feb7f))
* bump @vitejs/plugin-react from 5.2.0 to 6.1.1 in /frontend ([#139](https://github.com/czbiohub-sf/gene2fish/issues/139)) ([11c4408](https://github.com/czbiohub-sf/gene2fish/commit/11c4408a1a1783f19f5b356b5eb12b33aacd4fb5))
* bump actions/checkout from 4.4.0 to 7.0.1 ([#117](https://github.com/czbiohub-sf/gene2fish/issues/117)) ([986e760](https://github.com/czbiohub-sf/gene2fish/commit/986e7608beed86871101a77a156087f71142ce93))
* bump actions/setup-node from 4.4.0 to 7.0.0 ([#118](https://github.com/czbiohub-sf/gene2fish/issues/118)) ([74026be](https://github.com/czbiohub-sf/gene2fish/commit/74026be9a610e4a904ee475596d8c7b3470903ac))
* bump boto3 from 1.43.36 to 1.43.67 ([#125](https://github.com/czbiohub-sf/gene2fish/issues/125)) ([f8f78a2](https://github.com/czbiohub-sf/gene2fish/commit/f8f78a2f6eb14a3321336a6579eb418822147005))
* bump fastapi from 0.135.3 to 0.141.1 ([#98](https://github.com/czbiohub-sf/gene2fish/issues/98)) ([c5145ad](https://github.com/czbiohub-sf/gene2fish/commit/c5145ad35fbfd66d38e9cec5d302eeb212813437))
* bump idna from 3.17 to 3.19 ([#33](https://github.com/czbiohub-sf/gene2fish/issues/33)) ([6fb91bb](https://github.com/czbiohub-sf/gene2fish/commit/6fb91bbd468e71cb53083cc14be78e00ad57200b))
* bump matplotlib from 3.10.8 to 3.11.2 ([#87](https://github.com/czbiohub-sf/gene2fish/issues/87)) ([dda1652](https://github.com/czbiohub-sf/gene2fish/commit/dda165258fccbb847f79acbdb9d1ac161ef34c87))
* bump pandas from 3.0.2 to 3.0.5 ([#90](https://github.com/czbiohub-sf/gene2fish/issues/90)) ([d703af7](https://github.com/czbiohub-sf/gene2fish/commit/d703af7e3ae1cf45a16831835f18a92b59b0568f))
* bump pydantic from 2.13.0 to 2.13.5 ([#18](https://github.com/czbiohub-sf/gene2fish/issues/18)) ([4cb96b9](https://github.com/czbiohub-sf/gene2fish/commit/4cb96b90893501ec0752e7135fae21cfce17bd40))
* bump pytest from 9.0.3 to 9.1.1 ([#53](https://github.com/czbiohub-sf/gene2fish/issues/53)) ([7a706a8](https://github.com/czbiohub-sf/gene2fish/commit/7a706a8eb2326d4f139b4670c662415f07ebb7c4))
* bump starlette from 1.3.1 to 1.6.0 ([#124](https://github.com/czbiohub-sf/gene2fish/issues/124)) ([96dbc29](https://github.com/czbiohub-sf/gene2fish/commit/96dbc295ad2d001ada628af9fc550d0946cd01b9))
* bump vite from 8.0.16 to 8.2.2 in /frontend ([#137](https://github.com/czbiohub-sf/gene2fish/issues/137)) ([4761559](https://github.com/czbiohub-sf/gene2fish/commit/4761559a83902107ef1bd3e838197f6fd725f9da))

## [0.13.0](https://github.com/czbiohub-sf/gene2fish/compare/v0.12.0...v0.13.0) (2026-09-17)


### Features

* **infra:** migrate all environments to the Envoy Gateway ([#149](https://github.com/czbiohub-sf/gene2fish/issues/149)) ([33b8328](https://github.com/czbiohub-sf/gene2fish/commit/33b83282497d413081f976c76877f566f3109830))

## [0.12.0](https://github.com/czbiohub-sf/gene2fish/compare/v0.11.1...v0.12.0) (2026-09-15)


### Features

* serve mirrored ZFIN images from CZI S3 buckets in staging/prod (GEN-45) ([#135](https://github.com/czbiohub-sf/gene2fish/issues/135)) ([ccac9a0](https://github.com/czbiohub-sf/gene2fish/commit/ccac9a063de0a69b236cef54f27f3901eaa40d0f))
* serve mirrored ZFIN images from CZI-managed S3 bucket in rdev (GEN-45) ([#134](https://github.com/czbiohub-sf/gene2fish/issues/134)) ([cd48e99](https://github.com/czbiohub-sf/gene2fish/commit/cd48e99aff56ef805d20456549367d94b24f2306))


### Bug Fixes

* return sanitized URL from ZFIN image validator (CodeQL py/full-ssrf) ([#143](https://github.com/czbiohub-sf/gene2fish/issues/143)) ([19f496b](https://github.com/czbiohub-sf/gene2fish/commit/19f496bb98c9f4454eb8fe77ce64ea56eed7dae2))

## [0.11.1](https://github.com/czbiohub-sf/gene2fish/compare/v0.11.0...v0.11.1) (2026-09-08)


### Bug Fixes

* allow Vercel iframe embeds ([#141](https://github.com/czbiohub-sf/gene2fish/issues/141)) ([d24ca6f](https://github.com/czbiohub-sf/gene2fish/commit/d24ca6f15a213e5d932b4579cc596e2c070790f2))

## [0.11.0](https://github.com/czbiohub-sf/gene2fish/compare/v0.10.0...v0.11.0) (2026-08-25)


### Features

* prepare Gene2Fish for public ZebraHub embed launch (GEN-46) ([#132](https://github.com/czbiohub-sf/gene2fish/issues/132)) ([581c569](https://github.com/czbiohub-sf/gene2fish/commit/581c569a776dfd4cd097f7c6904765be41ed071e))

## [0.10.0](https://github.com/czbiohub-sf/gene2fish/compare/v0.9.0...v0.10.0) (2026-08-17)


### Features

* add clear controls to reset comparison filters (GEN-26) ([#129](https://github.com/czbiohub-sf/gene2fish/issues/129)) ([feb2768](https://github.com/czbiohub-sf/gene2fish/commit/feb2768a30df6044164270510843dfa8b69339a0))
* sort enabled anatomy options above disabled ones (GEN-23) ([#131](https://github.com/czbiohub-sf/gene2fish/issues/131)) ([742dfe2](https://github.com/czbiohub-sf/gene2fish/commit/742dfe26de6e8a230c285548d30a0869153b50b8))

## [0.9.0](https://github.com/czbiohub-sf/gene2fish/compare/v0.8.0...v0.9.0) (2026-08-13)


### Features

* track per-image Plausible views (GEN-40) ([#126](https://github.com/czbiohub-sf/gene2fish/issues/126)) ([0973002](https://github.com/czbiohub-sf/gene2fish/commit/0973002cb0305e1f68246a602288ad84f0d26363))

## [0.8.0](https://github.com/czbiohub-sf/gene2fish/compare/v0.7.0...v0.8.0) (2026-08-11)


### Features

* report backend errors to Sentry (GEN-37) ([#119](https://github.com/czbiohub-sf/gene2fish/issues/119)) ([d788c40](https://github.com/czbiohub-sf/gene2fish/commit/d788c40c45bed123b87ff67b3f4f71430b074aef))
* report frontend errors to Sentry (GEN-37) ([#121](https://github.com/czbiohub-sf/gene2fish/issues/121)) ([6e0e475](https://github.com/czbiohub-sf/gene2fish/commit/6e0e475f397ddb2d1e0e74e98dce4ff6bb86b439))

## [0.7.0](https://github.com/czbiohub-sf/gene2fish/compare/v0.6.3...v0.7.0) (2026-08-11)


### Features

* **security:** batch limits, slim runtime image, security headers & CI hardening (GEN-4/5/6/7/8) ([#113](https://github.com/czbiohub-sf/gene2fish/issues/113)) ([70797f4](https://github.com/czbiohub-sf/gene2fish/commit/70797f44f4ce59247e58244e742452ec78394a40))

## [0.6.3](https://github.com/czbiohub-sf/gene2fish/compare/v0.6.2...v0.6.3) (2026-08-07)


### Bug Fixes

* **images:** serve medium-res grid images instead of tiny thumbnails (GEN-36) ([#108](https://github.com/czbiohub-sf/gene2fish/issues/108)) ([7acaad8](https://github.com/czbiohub-sf/gene2fish/commit/7acaad8a3747854d2b8fd8f69c3e05a3b150b59f))

## [0.6.2](https://github.com/czbiohub-sf/gene2fish/compare/v0.6.1...v0.6.2) (2026-07-18)


### Bug Fixes

* **images:** remove the 150ms grid load throttle now that cells use thumbnails ([#84](https://github.com/czbiohub-sf/gene2fish/issues/84)) ([0a32d23](https://github.com/czbiohub-sf/gene2fish/commit/0a32d2376346fcf9b494c4b3172b6e5fe165f8f9))

## [0.6.1](https://github.com/czbiohub-sf/gene2fish/compare/v0.6.0...v0.6.1) (2026-07-18)


### Bug Fixes

* **image-proxy:** fall back to plain .jpg when ZFIN lacks the annotated variant ([#81](https://github.com/czbiohub-sf/gene2fish/issues/81)) ([f77f84f](https://github.com/czbiohub-sf/gene2fish/commit/f77f84fe0506588c9ea58b0ea2949596730ed7e1))

## [0.6.0](https://github.com/czbiohub-sf/gene2fish/compare/v0.5.0...v0.6.0) (2026-07-15)


### Features

* **analytics:** add Plausible tracking snippet (GEN-28) ([#77](https://github.com/czbiohub-sf/gene2fish/issues/77)) ([448aed4](https://github.com/czbiohub-sf/gene2fish/commit/448aed4dec6bf1748915f1e0cd69267c857d9884))
* **filters:** make stage/anatomy options context-aware (GEN-23) ([#70](https://github.com/czbiohub-sf/gene2fish/issues/70)) ([5f9cfad](https://github.com/czbiohub-sf/gene2fish/commit/5f9cfad54de546cd31cd189d4a937750113666c8))
* **frontend:** add favicon for gene2fish (GEN-25) ([#69](https://github.com/czbiohub-sf/gene2fish/issues/69)) ([4809990](https://github.com/czbiohub-sf/gene2fish/commit/4809990111859ec80aec287760127fc01dbae481))
* **references:** add ZFIN knowledgebase citation (GEN-30) ([#76](https://github.com/czbiohub-sf/gene2fish/issues/76)) ([ed5058e](https://github.com/czbiohub-sf/gene2fish/commit/ed5058ef260fde2fcef7288fcca3ddd8d99adccb))
* switch prod access from Okta to basic auth for external demos (CNTR-101) ([#59](https://github.com/czbiohub-sf/gene2fish/issues/59)) ([3c99592](https://github.com/czbiohub-sf/gene2fish/commit/3c99592bd6e1f47f5f431d3303f5a7fb4136db6a))


### Bug Fixes

* **ci:** remove dependabot auto-merge to require human review ([#65](https://github.com/czbiohub-sf/gene2fish/issues/65)) ([5ee201a](https://github.com/czbiohub-sf/gene2fish/commit/5ee201a554e19ea4dbf06416d18c6db8147c8134))
* **cors:** drop localhost dev origins from deployed environments ([#67](https://github.com/czbiohub-sf/gene2fish/issues/67)) ([42b1fe7](https://github.com/czbiohub-sf/gene2fish/commit/42b1fe7399630ea6eb9dbc5a9950cfc68356e1e8))
* **image-proxy:** refuse redirects when fetching ZFIN images (SSRF) ([#66](https://github.com/czbiohub-sf/gene2fish/issues/66)) ([5177701](https://github.com/czbiohub-sf/gene2fish/commit/5177701950a8d02d06d32f755a61c8c8653a8592))
* **image-proxy:** reject non-image content and add nosniff (XSS) ([#68](https://github.com/czbiohub-sf/gene2fish/issues/68)) ([1fc4c52](https://github.com/czbiohub-sf/gene2fish/commit/1fc4c5231b2ff378f68711f95364398196140e22))

## [0.5.0](https://github.com/czbiohub-sf/gene2fish/compare/v0.4.0...v0.5.0) (2026-06-25)


### Features

* serve ZFIN images from our own S3 mirror to survive ZFIN outages (GEN-22) ([#49](https://github.com/czbiohub-sf/gene2fish/issues/49)) ([0d3a926](https://github.com/czbiohub-sf/gene2fish/commit/0d3a926648140ae16edb7afa4628add98637a1ea))

## [0.4.0](https://github.com/czbiohub-sf/gene2fish/compare/v0.3.1...v0.4.0) (2026-06-23)


### Features

* support gene search by previous and alias names (GEN-18) ([#46](https://github.com/czbiohub-sf/gene2fish/issues/46)) ([542f4b5](https://github.com/czbiohub-sf/gene2fish/commit/542f4b5c762421321b8dfcc922168361780acf20))

## [0.3.1](https://github.com/czbiohub-sf/gene2fish/compare/v0.3.0...v0.3.1) (2026-06-19)


### Bug Fixes

* show no-image feedback in empty gene cells ([#37](https://github.com/czbiohub-sf/gene2fish/issues/37)) ([3eb93bd](https://github.com/czbiohub-sf/gene2fish/commit/3eb93bd4e99b767df05500ebed7ec1b0c429c993))

## [0.3.0](https://github.com/czbiohub-sf/gene2fish/compare/v0.2.0...v0.3.0) (2026-06-12)


### Features

* update anatomy filters and table export ([#34](https://github.com/czbiohub-sf/gene2fish/issues/34)) ([b5443b9](https://github.com/czbiohub-sf/gene2fish/commit/b5443b95f1a68203ad30881a5421b6996b563448))

## [0.2.0](https://github.com/czbiohub-sf/gene2fish/compare/v0.1.0...v0.2.0) (2026-06-03)


### Features

* build top-level layout and filters ([#25](https://github.com/czbiohub-sf/gene2fish/issues/25)) ([1991080](https://github.com/czbiohub-sf/gene2fish/commit/19910802d54986249e6607769b0abaac1cca98d3))

## [0.1.0](https://github.com/czbiohub-sf/gene2fish/compare/v0.0.1...v0.1.0) (2026-05-30)


### Features

* adding version version of the image extractor ([d3731ca](https://github.com/czbiohub-sf/gene2fish/commit/d3731caedbf5e60a12e62058cb22a2465ddd1cf0))
* initial app build with extractor fixes ([5858331](https://github.com/czbiohub-sf/gene2fish/commit/5858331a2589d066e9a2bbb5c7af01f6ba8ddb1d))


### Bug Fixes

* **deps:** bump starlette to 1.2.0 and idna to 3.17 to patch CVEs (GEN-2) ([#8](https://github.com/czbiohub-sf/gene2fish/issues/8)) ([5a5cf50](https://github.com/czbiohub-sf/gene2fish/commit/5a5cf50b53db4ae24fdfc1fdb37124b09d158d2d))
* **infra:** use ingress.rules instead of host scalar for prod/staging ([#7](https://github.com/czbiohub-sf/gene2fish/issues/7)) ([96945a8](https://github.com/czbiohub-sf/gene2fish/commit/96945a8833f469daf52b53efe6f582f46f9e0d40))
