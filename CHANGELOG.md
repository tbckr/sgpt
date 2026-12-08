# Changelog

## [2.21.4](https://github.com/tbckr/sgpt/compare/v2.21.3...v2.21.4) (2026-12-08)


### Bug Fixes

* **deps:** update module github.com/sashabaranov/go-openai to v1.42.1 ([f99e368](https://github.com/tbckr/sgpt/commit/f99e368c345171ecbf81b21d8333e4102ea0f910))
* **deps:** update module github.com/sashabaranov/go-openai to v1.43.0 ([482b498](https://github.com/tbckr/sgpt/commit/482b498ad1b9f7ac26e9341e60e49d6bbb541853))
* **deps:** update module github.com/sashabaranov/go-openai to v1.44.0 ([f6b3449](https://github.com/tbckr/sgpt/commit/f6b344985bac13ebfa40071c386580ccca702e40))

## [2.21.3](https://github.com/tbckr/sgpt/compare/v2.21.2...v2.21.3) (2026-09-03)


### Bug Fixes

* **api:** use correct viper keys for maxTokens and topP ([#396](https://github.com/tbckr/sgpt/issues/396)) ([400fb78](https://github.com/tbckr/sgpt/commit/400fb7882bddeffd24994af4e5acb6b141ff5ef1)), closes [#395](https://github.com/tbckr/sgpt/issues/395)
* **api:** use MaxCompletionTokens instead of deprecated MaxTokens ([#394](https://github.com/tbckr/sgpt/issues/394)) ([dfeb8aa](https://github.com/tbckr/sgpt/commit/dfeb8aa5b24bd261fcf35d2023f2e908e95c12b4)), closes [#393](https://github.com/tbckr/sgpt/issues/393)
* **ci:** bump go directive to 1.26.8 to resolve govulncheck failures ([#398](https://github.com/tbckr/sgpt/issues/398)) ([e6ba976](https://github.com/tbckr/sgpt/commit/e6ba97658fca196660132253e5c58d75cfd56aaa)), closes [#397](https://github.com/tbckr/sgpt/issues/397)
* **deps:** update module github.com/jarcoal/httpmock to v1.4.2 ([3306e31](https://github.com/tbckr/sgpt/commit/3306e31041c840a4bfe9037e4456f59787d9be46))
* **deps:** update module github.com/sashabaranov/go-openai to v1.42.0 ([a46e1cc](https://github.com/tbckr/sgpt/commit/a46e1cc07baff775a9f3577407e0227fcf32523f))
* **deps:** update module github.com/stretchr/testify to v1.12.0 ([f520db4](https://github.com/tbckr/sgpt/commit/f520db44f7024a39d5886f574fe3302c76b686cd))
* **deps:** update module github.com/stretchr/testify to v1.12.1 ([34b9b85](https://github.com/tbckr/sgpt/commit/34b9b852ba22fc09a2971f35254802fbb67a7654))

## [2.21.2](https://github.com/tbckr/sgpt/compare/v2.21.1...v2.21.2) (2026-07-20)


### Bug Fixes

* address security issues in chat rm, --input path containment, and image size ([#382](https://github.com/tbckr/sgpt/issues/382)) ([b3e598c](https://github.com/tbckr/sgpt/commit/b3e598c95b62893699d4e84567deb240761e7595))
* **deps:** upgrade go to 1.26.5 ([63ef87c](https://github.com/tbckr/sgpt/commit/63ef87cdc44e35234f557744a1d17782efae1e74))
* input/exec bugs [#377](https://github.com/tbckr/sgpt/issues/377), [#379](https://github.com/tbckr/sgpt/issues/379), [#380](https://github.com/tbckr/sgpt/issues/380), [#381](https://github.com/tbckr/sgpt/issues/381) ([#385](https://github.com/tbckr/sgpt/issues/385)) ([906aa48](https://github.com/tbckr/sgpt/commit/906aa482abedef30958dd96526884b5a90c5349e))

## [2.21.1](https://github.com/tbckr/sgpt/compare/v2.21.0...v2.21.1) (2026-05-13)


### Bug Fixes

* **config:** allow http OPENAI_API_BASE for loopback and RFC1918 ([#372](https://github.com/tbckr/sgpt/issues/372)) ([08ccc0f](https://github.com/tbckr/sgpt/commit/08ccc0fa58b9fcbfcab655876c7d4972b61171d7))

## [2.21.0](https://github.com/tbckr/sgpt/compare/v2.20.0...v2.21.0) (2026-05-05)


### Features

* **chat:** create session files with 0600 owner-only permissions ([#366](https://github.com/tbckr/sgpt/issues/366)) ([d29d346](https://github.com/tbckr/sgpt/commit/d29d3464496682bb94ec23c316aa9e1e81b39c01))
* **config:** validate OPENAI_API_BASE against SSRF risks ([#367](https://github.com/tbckr/sgpt/issues/367)) ([262af09](https://github.com/tbckr/sgpt/commit/262af0936bebf0e53393e40c3360378cc8b571f9))
* **input:** restrict --input file reads to safe roots ([#369](https://github.com/tbckr/sgpt/issues/369)) ([757d173](https://github.com/tbckr/sgpt/commit/757d17378e9ff5821d62f552ea9f30ef2641b2f5))
* **stdin:** cap input size to prevent unbounded memory growth ([#368](https://github.com/tbckr/sgpt/issues/368)) ([151bab9](https://github.com/tbckr/sgpt/commit/151bab9f8a130cf2e868ca5124dd77cab5f512d0))

## [2.20.0](https://github.com/tbckr/sgpt/compare/v2.19.0...v2.20.0) (2026-04-26)


### Features

* give the OpenAI HTTP transport dial and header timeouts ([#363](https://github.com/tbckr/sgpt/issues/363)) ([177a1cd](https://github.com/tbckr/sgpt/commit/177a1cd755e32c2e9172ffcf27f19b87914c19d7)), closes [#357](https://github.com/tbckr/sgpt/issues/357)
* **shell:** reject multi-line LLM output so bash -c can't execute hidden commands ([#365](https://github.com/tbckr/sgpt/issues/365)) ([d3ba6ad](https://github.com/tbckr/sgpt/commit/d3ba6ad0df0c675088d74cfafa535b85e7c35985)), closes [#360](https://github.com/tbckr/sgpt/issues/360)

## [2.19.0](https://github.com/tbckr/sgpt/compare/v2.18.0...v2.19.0) (2026-03-01)


### Features

* **lint:** enforce full linting and fix reported issues ([#351](https://github.com/tbckr/sgpt/issues/351)) ([14f0d36](https://github.com/tbckr/sgpt/commit/14f0d361a8a722c16c6fcada3f42c52e69902e47))


### Bug Fixes

* fix env isolation and add DI improvements ([#354](https://github.com/tbckr/sgpt/issues/354)) ([9b8bfb8](https://github.com/tbckr/sgpt/commit/9b8bfb82f30493d7b52730620a082735868c7cc1))

## [2.18.0](https://github.com/tbckr/sgpt/compare/v2.17.6...v2.18.0) (2026-02-26)


### Features

* add prompt templating with --template flag ([#349](https://github.com/tbckr/sgpt/issues/349)) ([8bf40f9](https://github.com/tbckr/sgpt/commit/8bf40f9d980e41dc4126b8d719e7c36aad42d3bd))

## [2.17.6](https://github.com/tbckr/sgpt/compare/v2.17.5...v2.17.6) (2026-02-18)


### Bug Fixes

* security fixes ([#347](https://github.com/tbckr/sgpt/issues/347)) ([288f76c](https://github.com/tbckr/sgpt/commit/288f76c3ea884d4399ab28910fd332a28db58eea))

## [2.17.5](https://github.com/tbckr/sgpt/compare/v2.17.4...v2.17.5) (2026-02-08)


### Bug Fixes

* correct boolean logic in image URL detect ([#344](https://github.com/tbckr/sgpt/issues/344)) ([407cfd8](https://github.com/tbckr/sgpt/commit/407cfd8c2296a2cf06c7eb1c6288288421ce9a24))
* fix govulncheck by upgrading go ([#346](https://github.com/tbckr/sgpt/issues/346)) ([33e6ce4](https://github.com/tbckr/sgpt/commit/33e6ce45207b09cefab22a745e3d5129bcf17ec0))

## [2.17.4](https://github.com/tbckr/sgpt/compare/v2.17.3...v2.17.4) (2026-01-08)


### Bug Fixes

* fix goreleaser docker build ([d6d6925](https://github.com/tbckr/sgpt/commit/d6d6925225d003322527a54f6d8c5991818f0f94))

## [2.17.3](https://github.com/tbckr/sgpt/compare/v2.17.2...v2.17.3) (2026-01-08)


### Bug Fixes

* fix gorelaser docker image build ([8cdcde9](https://github.com/tbckr/sgpt/commit/8cdcde99c72f13856b51271bc8f2351969c2a492))

## [2.17.2](https://github.com/tbckr/sgpt/compare/v2.17.1...v2.17.2) (2026-01-08)


### Bug Fixes

* **deps:** update module github.com/spf13/cobra to v1.10.2 ([e87bc36](https://github.com/tbckr/sgpt/commit/e87bc3602b12f7db043c92f09776047f5f8e0ebf))
* upgrade gh action to fix error ([7f5546f](https://github.com/tbckr/sgpt/commit/7f5546f1752af6adcb60b6ba64695300ef37f5e9))

## [2.17.1](https://github.com/tbckr/sgpt/compare/v2.17.0...v2.17.1) (2025-10-10)


### Bug Fixes

* **deps:** update module github.com/jarcoal/httpmock to v1.4.0 ([abd2da9](https://github.com/tbckr/sgpt/commit/abd2da9b9694a26a6db250a1c3f50bc9315649de))
* **deps:** update module github.com/jarcoal/httpmock to v1.4.1 ([b0ef981](https://github.com/tbckr/sgpt/commit/b0ef981c82bac34c9cfbbf1b5e4b9ca3aaff054e))
* **deps:** update module github.com/muesli/mango-cobra to v1.3.0 ([f538770](https://github.com/tbckr/sgpt/commit/f538770cae2936de09ac6e4618935e934ad7a99d))
* **deps:** update module github.com/sashabaranov/go-openai to v1.38.2 ([3615f98](https://github.com/tbckr/sgpt/commit/3615f98a5f0ddb7c4c831ec430ebf89ffded1569))
* **deps:** update module github.com/sashabaranov/go-openai to v1.38.3 ([501a871](https://github.com/tbckr/sgpt/commit/501a871de8531918dde45bd4e54fbcda3ac99cc1))
* **deps:** update module github.com/sashabaranov/go-openai to v1.39.0 ([86ff84f](https://github.com/tbckr/sgpt/commit/86ff84f67de4929b833c2aa96236db6a6bf59576))
* **deps:** update module github.com/sashabaranov/go-openai to v1.39.1 ([8b874ce](https://github.com/tbckr/sgpt/commit/8b874ce922275d244440b74f04f84e61bcf64752))
* **deps:** update module github.com/sashabaranov/go-openai to v1.40.0 ([6762dda](https://github.com/tbckr/sgpt/commit/6762dda173c3ad24277dd3fdc6b500bcc10c43ed))
* **deps:** update module github.com/sashabaranov/go-openai to v1.40.1 ([9516dd3](https://github.com/tbckr/sgpt/commit/9516dd3e4922e9d4a2f573258df555a6ae9192f4))
* **deps:** update module github.com/sashabaranov/go-openai to v1.40.2 ([0044c17](https://github.com/tbckr/sgpt/commit/0044c17158708b6261f8bcc5b9040656b1200cd6))
* **deps:** update module github.com/sashabaranov/go-openai to v1.40.3 ([d4b7138](https://github.com/tbckr/sgpt/commit/d4b71382df0aaf92968b71335844362aec7af428))
* **deps:** update module github.com/sashabaranov/go-openai to v1.40.4 ([797eb25](https://github.com/tbckr/sgpt/commit/797eb25268673ac42b872a37a0f2ca3a5a77d786))
* **deps:** update module github.com/sashabaranov/go-openai to v1.40.5 ([0c0986b](https://github.com/tbckr/sgpt/commit/0c0986b0a0d029ba8556fc49659910e243e6dd5a))
* **deps:** update module github.com/sashabaranov/go-openai to v1.41.0 ([63c89b6](https://github.com/tbckr/sgpt/commit/63c89b6a9e11a30099f43025775239ac3b3782e1))
* **deps:** update module github.com/sashabaranov/go-openai to v1.41.1 ([67dbb72](https://github.com/tbckr/sgpt/commit/67dbb72a4dc1a59ac4624cc39a82736b51faec78))
* **deps:** update module github.com/sashabaranov/go-openai to v1.41.2 ([0000ee9](https://github.com/tbckr/sgpt/commit/0000ee95ebcdf18feb3428821fe79f46aa42136d))
* **deps:** update module github.com/spf13/cobra to v1.10.0 ([e891843](https://github.com/tbckr/sgpt/commit/e891843a065453a07ef342db2e434538c3f819fd))
* **deps:** update module github.com/spf13/cobra to v1.10.1 ([9fddc77](https://github.com/tbckr/sgpt/commit/9fddc77feb507ab21d2e064ba8891dc60db5206f))
* **deps:** update module github.com/spf13/viper to v1.21.0 ([d369344](https://github.com/tbckr/sgpt/commit/d369344dbaf62f7650a8a043e08b103ab06aab86))
* **deps:** update module github.com/stretchr/testify to v1.11.0 ([b732cc2](https://github.com/tbckr/sgpt/commit/b732cc20bb4c7543ccc83576b319d0e330af2116))
* **deps:** update module github.com/stretchr/testify to v1.11.1 ([0401ac7](https://github.com/tbckr/sgpt/commit/0401ac75fe93621040440eb8254a6e4a730ee8a2))

## [2.17.0](https://github.com/tbckr/sgpt/compare/v2.16.0...v2.17.0) (2025-04-11)


### Features

* add documentation for OpenRouter API support ([fe9a201](https://github.com/tbckr/sgpt/commit/fe9a2018dac0d420a69e3abf89605e0fbd8ff7e8))


### Bug Fixes

* **deps:** update module github.com/sashabaranov/go-openai to v1.38.0 ([5ae0bf7](https://github.com/tbckr/sgpt/commit/5ae0bf7becbc30c222368728a83c5c59bd6739dc))
* **deps:** update module github.com/sashabaranov/go-openai to v1.38.1 ([3ca1bcf](https://github.com/tbckr/sgpt/commit/3ca1bcfbe8359da57cb5317b63bbfdb2e706ed8b))
* **deps:** update module github.com/spf13/viper to v1.20.0 ([b4bbaf7](https://github.com/tbckr/sgpt/commit/b4bbaf73b2b42782e1ca30982fd8f10bbe0fd905))
* **deps:** update module github.com/spf13/viper to v1.20.1 ([1eb0d27](https://github.com/tbckr/sgpt/commit/1eb0d2783fce2bc52696649a6a5eed7838e6e19c))

## [2.16.0](https://github.com/tbckr/sgpt/compare/v2.15.0...v2.16.0) (2025-02-25)


### Features

* add information and alias regarding o1 model support ([40b567a](https://github.com/tbckr/sgpt/commit/40b567ac78145cd9bcf391046d72cc055dc00ed5))
* add nix/flake support ([#289](https://github.com/tbckr/sgpt/issues/289)) ([a543632](https://github.com/tbckr/sgpt/commit/a543632d96fc0eb2f158b243c9b1b4fab52d087c))
* upgrade go to 1.24 ([#300](https://github.com/tbckr/sgpt/issues/300)) ([afa966e](https://github.com/tbckr/sgpt/commit/afa966ee777cdc28a9c1cfdb33f7a93ca503227b))


### Bug Fixes

* add o1 doc to toc and fix o1 example in readme ([42924c7](https://github.com/tbckr/sgpt/commit/42924c780e95dea049f214a9bbf2907ad221164f))
* **deps:** update module github.com/sashabaranov/go-openai to v1.30.0 ([83d12eb](https://github.com/tbckr/sgpt/commit/83d12ebc5f154134edcf03e7cd520f66d57da075))
* **deps:** update module github.com/sashabaranov/go-openai to v1.30.3 ([ddd6671](https://github.com/tbckr/sgpt/commit/ddd667144c0a4f81bc10523b231f8125f32dd8fa))
* **deps:** update module github.com/sashabaranov/go-openai to v1.31.0 ([b57aaa4](https://github.com/tbckr/sgpt/commit/b57aaa4f7dad1ecb0bf64b3ac8d15e8d09a5f54b))
* **deps:** update module github.com/sashabaranov/go-openai to v1.32.0 ([84570ed](https://github.com/tbckr/sgpt/commit/84570edaa5e4ba36b6af38a62dafd8404a6bea83))
* **deps:** update module github.com/sashabaranov/go-openai to v1.32.1 ([421be6c](https://github.com/tbckr/sgpt/commit/421be6cc27df35f51c29075ea1eca4a0ec9ddac7))
* **deps:** update module github.com/sashabaranov/go-openai to v1.32.2 ([404e925](https://github.com/tbckr/sgpt/commit/404e925cb82c20977a78845937dcf07f8c4eb5ef))
* **deps:** update module github.com/sashabaranov/go-openai to v1.32.3 ([b5e02e2](https://github.com/tbckr/sgpt/commit/b5e02e2518e3b7836be9c32f0fce746a944e5be8))
* **deps:** update module github.com/sashabaranov/go-openai to v1.32.4 ([1d6585f](https://github.com/tbckr/sgpt/commit/1d6585f8658c2a2183e70ee8813a1af3b6bdb05a))
* **deps:** update module github.com/sashabaranov/go-openai to v1.32.5 ([4760435](https://github.com/tbckr/sgpt/commit/4760435d2c17a94272145e660b3ec80f2b8e310d))
* **deps:** update module github.com/sashabaranov/go-openai to v1.35.6 ([3bc7822](https://github.com/tbckr/sgpt/commit/3bc78221225e11e55b7735a141fbe1ae89b49111))
* **deps:** update module github.com/sashabaranov/go-openai to v1.35.7 ([b43c1b4](https://github.com/tbckr/sgpt/commit/b43c1b493199ba91a7667cb79aaac04fd6db19cd))
* **deps:** update module github.com/sashabaranov/go-openai to v1.36.0 ([822bb88](https://github.com/tbckr/sgpt/commit/822bb884859ae6277480b127dd30019636308ba1))
* **deps:** update module github.com/sashabaranov/go-openai to v1.36.1 ([f460852](https://github.com/tbckr/sgpt/commit/f4608526a3f2dd3144340e247fa329591cedda04))
* **deps:** update module github.com/sashabaranov/go-openai to v1.37.0 ([7dc0c9e](https://github.com/tbckr/sgpt/commit/7dc0c9e22aa9520a5dac45f9b0d1e616cbec9edd))
* **deps:** update module github.com/spf13/cobra to v1.9.0 ([ca3a9a3](https://github.com/tbckr/sgpt/commit/ca3a9a3ac36e97133fbb23f7573c78526afd3376))
* **deps:** update module github.com/spf13/cobra to v1.9.1 ([19b1a17](https://github.com/tbckr/sgpt/commit/19b1a17d35f649b6c4be6bda8b57742db6ee1fb3))
* **deps:** update module github.com/stretchr/testify to v1.10.0 ([bc7558e](https://github.com/tbckr/sgpt/commit/bc7558e1ba826fc9596d3390734d4ec4e4962e18))
* **docs:** fix o1 example in docs ([62b5178](https://github.com/tbckr/sgpt/commit/62b51787cfeed6863083dc65f11913356d8cd2da))

## [2.15.0](https://github.com/tbckr/sgpt/compare/v2.14.1...v2.15.0) (2024-09-20)


### Features

* upgrade golang version ([#280](https://github.com/tbckr/sgpt/issues/280)) ([6a8fe3e](https://github.com/tbckr/sgpt/commit/6a8fe3e2252ee1e738f293c07ce4abdb823e92b0))


### Bug Fixes

* **deps:** update module github.com/sashabaranov/go-openai to v1.23.1 ([4d63646](https://github.com/tbckr/sgpt/commit/4d63646e7ab210cee521108e77341023ceffd20b))
* **deps:** update module github.com/sashabaranov/go-openai to v1.24.0 ([e4cafde](https://github.com/tbckr/sgpt/commit/e4cafde70297e8f002661175a4e72d6eb7342b16))
* **deps:** update module github.com/sashabaranov/go-openai to v1.24.1 ([ebe96df](https://github.com/tbckr/sgpt/commit/ebe96dfa04f5942fdbc76c296f857e8acb8912c0))
* **deps:** update module github.com/sashabaranov/go-openai to v1.24.2 ([ee181ea](https://github.com/tbckr/sgpt/commit/ee181ea0384c7a541aa10947161ecab30b1ec60e))
* **deps:** update module github.com/sashabaranov/go-openai to v1.25.0 ([b71ec16](https://github.com/tbckr/sgpt/commit/b71ec161d027602ef717ee7df07a1eb891c9ffdd))
* **deps:** update module github.com/sashabaranov/go-openai to v1.26.0 ([d9f4eae](https://github.com/tbckr/sgpt/commit/d9f4eae2b4c783b9ae453fd1e2726da0130b7cd9))
* **deps:** update module github.com/sashabaranov/go-openai to v1.26.1 ([656b8d1](https://github.com/tbckr/sgpt/commit/656b8d1b8e2a754b35588df0b0b02f8e5206a275))
* **deps:** update module github.com/sashabaranov/go-openai to v1.26.2 ([5d9e998](https://github.com/tbckr/sgpt/commit/5d9e9988babffefdf6a530d67bb441097ceef8a9))
* **deps:** update module github.com/sashabaranov/go-openai to v1.26.3 ([c59d1ea](https://github.com/tbckr/sgpt/commit/c59d1eafb604296062a6ff5ba7db6ba055eef2c5))
* **deps:** update module github.com/sashabaranov/go-openai to v1.27.0 ([bb03fc9](https://github.com/tbckr/sgpt/commit/bb03fc9036d9e14301c798c526dc37d6a8242fce))
* **deps:** update module github.com/sashabaranov/go-openai to v1.27.1 ([c6af444](https://github.com/tbckr/sgpt/commit/c6af444d4dce5d4dd9c516a03abdbbd060496556))
* **deps:** update module github.com/sashabaranov/go-openai to v1.28.0 ([11b9e3a](https://github.com/tbckr/sgpt/commit/11b9e3aeac15bf02ec6165d495a173098fb424b9))
* **deps:** update module github.com/sashabaranov/go-openai to v1.28.1 ([06c2f2e](https://github.com/tbckr/sgpt/commit/06c2f2ef460f02a727e22633b8f45111e173d855))
* **deps:** update module github.com/sashabaranov/go-openai to v1.28.2 ([15fa51f](https://github.com/tbckr/sgpt/commit/15fa51fe69a1b03ef7701f1a12b2ea41fda05aaa))
* **deps:** update module github.com/sashabaranov/go-openai to v1.28.3 ([d16d2b5](https://github.com/tbckr/sgpt/commit/d16d2b57370a4e7cbc03d95581504cfdd1063107))
* **deps:** update module github.com/sashabaranov/go-openai to v1.29.0 ([aea1efb](https://github.com/tbckr/sgpt/commit/aea1efb556af68d6bf146955a9a4c01e4daecd19))
* **deps:** update module github.com/sashabaranov/go-openai to v1.29.1 ([622006f](https://github.com/tbckr/sgpt/commit/622006f4492d904f6b2ef21286bd5e56b7614611))
* **deps:** update module github.com/sashabaranov/go-openai to v1.29.2 ([2b14775](https://github.com/tbckr/sgpt/commit/2b14775e63a906472c2e80623edba410c06f0542))
* **deps:** update module github.com/spf13/cobra to v1.8.1 ([8c927e5](https://github.com/tbckr/sgpt/commit/8c927e57f067e9db91466be94b681b17866e31b7))
* **deps:** update module github.com/spf13/viper to v1.19.0 ([6518491](https://github.com/tbckr/sgpt/commit/65184913cdf1f8cf52a4d8793e66a81e5e45c288))
* fix chat subcommands ([#279](https://github.com/tbckr/sgpt/issues/279)) ([cf3b42f](https://github.com/tbckr/sgpt/commit/cf3b42f21382b0167029305a02993e6f88cec95f))
* update go version to 1.22.5 ([#269](https://github.com/tbckr/sgpt/issues/269)) ([2578a99](https://github.com/tbckr/sgpt/commit/2578a99bee846dbb4af72022e3c14cad90609089))

## [2.14.1](https://github.com/tbckr/sgpt/compare/v2.14.0...v2.14.1) (2024-05-14)


### Bug Fixes

* **goreleaser:** path to license file ([505c039](https://github.com/tbckr/sgpt/commit/505c0399caff03ad211ecd2cbae556e8ce68b188))

## [2.14.0](https://github.com/tbckr/sgpt/compare/v2.13.0...v2.14.0) (2024-05-14)


### Features

* add infos for gpt-4o support ([cb20c3b](https://github.com/tbckr/sgpt/commit/cb20c3b6ffa6c2888724bde2d5b2a0ac0e0c1045))


### Bug Fixes

* **deps:** update module github.com/sashabaranov/go-openai to v1.20.4 ([0e9e17f](https://github.com/tbckr/sgpt/commit/0e9e17fc66de1b59294fe710b96cb6bc0d91f909))
* **deps:** update module github.com/sashabaranov/go-openai to v1.20.5 ([ff87600](https://github.com/tbckr/sgpt/commit/ff876000a406ea49fad2f7862370ebe5820915f9))
* **deps:** update module github.com/sashabaranov/go-openai to v1.21.0 ([1d9bf14](https://github.com/tbckr/sgpt/commit/1d9bf14a7ca34e93e1e0cb994ebc4e4a9e3cf96c))
* **deps:** update module github.com/sashabaranov/go-openai to v1.22.0 ([e463e41](https://github.com/tbckr/sgpt/commit/e463e41ba5da4bf8c9483a4dd0ba6a191dbcfd54))
* **deps:** update module github.com/sashabaranov/go-openai to v1.23.0 ([e620612](https://github.com/tbckr/sgpt/commit/e6206127b0487e98cbb797d1793ad8aaf4adbc30))
* **goreleaser:** remove deprecations ([64d2c47](https://github.com/tbckr/sgpt/commit/64d2c4749ee274ff167008a6e3ed495dd1b9cba6))
* use go version 1.22.3 in gha ([60b4aa1](https://github.com/tbckr/sgpt/commit/60b4aa17c19f2961e39d38305c88445b19deb4ee))
* use latest go version github workflows ([6e576d9](https://github.com/tbckr/sgpt/commit/6e576d92d51d2f1abba63912d65e5025ed3d5582))

## [2.13.0](https://github.com/tbckr/sgpt/compare/v2.12.0...v2.13.0) (2024-03-22)


### Features

* provide input via stdin and as an argument reopened ([#239](https://github.com/tbckr/sgpt/issues/239)) ([e282744](https://github.com/tbckr/sgpt/commit/e2827448ba30e7e146e53eeaa85bf52d7522db78))
* upgrade golang to 1.22.1 ([#236](https://github.com/tbckr/sgpt/issues/236)) ([ee685b4](https://github.com/tbckr/sgpt/commit/ee685b462bfe0f0ade3f9c55228299c3b7756ffa))


### Bug Fixes

* **deps:** update module github.com/sashabaranov/go-openai to v1.17.11 ([599efe2](https://github.com/tbckr/sgpt/commit/599efe261e74b9eafd38d6abcbbb361f30ae955b))
* **deps:** update module github.com/sashabaranov/go-openai to v1.18.1 ([03fcacb](https://github.com/tbckr/sgpt/commit/03fcacb549709ea37b2f7a12db6556b1e034a52c))
* **deps:** update module github.com/sashabaranov/go-openai to v1.18.2 ([6f8287e](https://github.com/tbckr/sgpt/commit/6f8287edd3daf79147ab1085918416c9ff2a186c))
* **deps:** update module github.com/sashabaranov/go-openai to v1.18.3 ([44d0c10](https://github.com/tbckr/sgpt/commit/44d0c10102b1a698ec4787a7cad55ff85fa67154))
* **deps:** update module github.com/sashabaranov/go-openai to v1.19.1 ([5f37484](https://github.com/tbckr/sgpt/commit/5f3748421ca67305b43d9408a9075d4e858c1d37))
* **deps:** update module github.com/sashabaranov/go-openai to v1.19.2 ([b5791d4](https://github.com/tbckr/sgpt/commit/b5791d460c699bb0934f79aa64437b86d94b92e3))
* **deps:** update module github.com/sashabaranov/go-openai to v1.19.3 ([#229](https://github.com/tbckr/sgpt/issues/229)) ([4937d36](https://github.com/tbckr/sgpt/commit/4937d363c62ed437f14ab4dc56b5d71db269ebf8))
* **deps:** update module github.com/sashabaranov/go-openai to v1.19.4 ([70cfcda](https://github.com/tbckr/sgpt/commit/70cfcda5a9667b0bccd903e5520a0bfa34c9a402))
* **deps:** update module github.com/sashabaranov/go-openai to v1.20.0 ([f281ad3](https://github.com/tbckr/sgpt/commit/f281ad3e2df1a5264f733a655db3b990f8504f26))
* **deps:** update module github.com/sashabaranov/go-openai to v1.20.1 ([ab11afd](https://github.com/tbckr/sgpt/commit/ab11afdcdaca6abcba9ba13623ef7b596f49be0c))
* **deps:** update module github.com/sashabaranov/go-openai to v1.20.2 ([a7a08b3](https://github.com/tbckr/sgpt/commit/a7a08b3887fcd6513d477fa66a21238f7c2b4481))
* **deps:** update module github.com/sashabaranov/go-openai to v1.20.3 ([0e0f014](https://github.com/tbckr/sgpt/commit/0e0f01408420641e9de18ba9e40085a21a0303df))
* **deps:** update module github.com/stretchr/testify to v1.9.0 ([6ab7914](https://github.com/tbckr/sgpt/commit/6ab7914a4eb41056ce5b9306879756d3f60baba4))
* update go version in go.mod ([351f551](https://github.com/tbckr/sgpt/commit/351f5516efdf17fdaa84816e49fd8a992eb3cf59))

## [2.12.0](https://github.com/tbckr/sgpt/compare/v2.11.2...v2.12.0) (2024-01-06)


### Features

* add doc for interactice shell session with rlwrap ([#217](https://github.com/tbckr/sgpt/issues/217)) ([8436ad8](https://github.com/tbckr/sgpt/commit/8436ad8f7bf564b96beddefa569afc744b7ac5db))
* revert docker base image to chainguard image for goreleaser ([b174253](https://github.com/tbckr/sgpt/commit/b17425386b02b4a668ef8da6d8c8fb2e22a08026))
* revert docker base image to chainguard images ([cfe3585](https://github.com/tbckr/sgpt/commit/cfe358588cca3b7099aec1180839122e030f3c5c))


### Bug Fixes

* **deps:** update module github.com/sashabaranov/go-openai to v1.17.10 ([#214](https://github.com/tbckr/sgpt/issues/214)) ([f495945](https://github.com/tbckr/sgpt/commit/f4959453e3b7baf97129570c5c56d2ae2674e632))
* set missing role of received message ([#216](https://github.com/tbckr/sgpt/issues/216)) ([9052ba6](https://github.com/tbckr/sgpt/commit/9052ba6f0eed4a617537aa1131e1a70985bfc50f))

## [2.11.2](https://github.com/tbckr/sgpt/compare/v2.11.1...v2.11.2) (2023-12-29)


### Bug Fixes

* do not build 389 arch docker images ([1aae8d4](https://github.com/tbckr/sgpt/commit/1aae8d465a45127c4cc3c297c1cbe95003ee12e2))

## [2.11.1](https://github.com/tbckr/sgpt/compare/v2.11.0...v2.11.1) (2023-12-29)


### Bug Fixes

* do not build 389 arch docker images ([d6280f4](https://github.com/tbckr/sgpt/commit/d6280f4768036a76be47e6caa64f4f6b799ccb65))

## [2.11.0](https://github.com/tbckr/sgpt/compare/v2.10.1...v2.11.0) (2023-12-29)


### Features

* use distroless base images for docker ([#200](https://github.com/tbckr/sgpt/issues/200)) ([456f7f7](https://github.com/tbckr/sgpt/commit/456f7f71cc8f0f30c8cde6129bbe5f7f27a308cf))

## [2.10.1](https://github.com/tbckr/sgpt/compare/v2.10.0...v2.10.1) (2023-12-26)


### Bug Fixes

* **deps:** update module github.com/spf13/viper to v1.18.2 ([72505d8](https://github.com/tbckr/sgpt/commit/72505d847893b90f61f964d31cc9e3a3799ed5a1))

## [2.10.0](https://github.com/tbckr/sgpt/compare/v2.9.0...v2.10.0) (2023-12-18)


### Features

* added docs for verifying artifacts and docker images ([e2d3c57](https://github.com/tbckr/sgpt/commit/e2d3c571c9c239b4bd4b51ce85fc403242124bd0))


### Bug Fixes

* **deps:** update module github.com/spf13/viper to v1.18.0 ([dc43029](https://github.com/tbckr/sgpt/commit/dc430292cec5abfb395721d45b464f7ee6dd6cc5))
* **deps:** update module github.com/spf13/viper to v1.18.1 ([1c765b6](https://github.com/tbckr/sgpt/commit/1c765b662ba04d6486785d90773b8e296bfb5c2f))
* use the v2 module in the go installation doc ([1a4dcc4](https://github.com/tbckr/sgpt/commit/1a4dcc4022ede0650e3e380940ddac0a44bcb32b))

## [2.9.0](https://github.com/tbckr/sgpt/compare/v2.8.1...v2.9.0) (2023-12-08)


### Features

* enable artifact signing via cosign ([#190](https://github.com/tbckr/sgpt/issues/190)) ([7d14805](https://github.com/tbckr/sgpt/commit/7d1480511173dcd8442aee239de8a58385b6d8b3))

## [2.8.1](https://github.com/tbckr/sgpt/compare/v2.8.0...v2.8.1) (2023-12-05)


### Bug Fixes

* **linux,deb:** wrong filepath for copyright notice ([688f435](https://github.com/tbckr/sgpt/commit/688f43514913f2e6e6fe84ff6801c765c6bac02e))

## [2.8.0](https://github.com/tbckr/sgpt/compare/v2.7.0...v2.8.0) (2023-12-04)


### Features

* add example ansible playbook as install option ([#185](https://github.com/tbckr/sgpt/issues/185)) ([c8ec2f2](https://github.com/tbckr/sgpt/commit/c8ec2f26b442458579fd350a52d832d5b582e9fa))
* adds initial support for gpt-4-vison ([#184](https://github.com/tbckr/sgpt/issues/184)) ([09b809a](https://github.com/tbckr/sgpt/commit/09b809a408f4da0d7c06b26d61a4a21674881c81))


### Bug Fixes

* **deps:** update module github.com/sashabaranov/go-openai to v1.17.9 ([5d1c773](https://github.com/tbckr/sgpt/commit/5d1c773a9b7a6bc8f2b3305bad8355497974e6fd))

## [2.7.0](https://github.com/tbckr/sgpt/compare/v2.6.1...v2.7.0) (2023-11-27)


### Features

* adds support for stream mode ([#183](https://github.com/tbckr/sgpt/issues/183)) ([463fa8b](https://github.com/tbckr/sgpt/commit/463fa8ba45392064f725cad20af2bf06ddbdb424))


### Bug Fixes

* **deps:** update module github.com/sashabaranov/go-openai to v1.17.8 ([b90605c](https://github.com/tbckr/sgpt/commit/b90605cbe9dde8ffe7f68bb264f2d878184ef060))

## [2.6.1](https://github.com/tbckr/sgpt/compare/v2.6.0...v2.6.1) (2023-11-25)


### Bug Fixes

* **deps:** update module github.com/sashabaranov/go-openai to v1.16.1 ([6f75f03](https://github.com/tbckr/sgpt/commit/6f75f03955b92a961232b6abfca3990d2015ce7b))
* **deps:** update module github.com/sashabaranov/go-openai to v1.17.1 ([760f00c](https://github.com/tbckr/sgpt/commit/760f00cb03be2d6024cbefda78a33038fabf0622))
* **deps:** update module github.com/sashabaranov/go-openai to v1.17.2 ([b8ed1ac](https://github.com/tbckr/sgpt/commit/b8ed1ac79cf0fd119d0da4aa9618e4455d89d7dc))
* **deps:** update module github.com/sashabaranov/go-openai to v1.17.3 ([3512ecc](https://github.com/tbckr/sgpt/commit/3512ecc6fa55adbd4d6fb1fd5ce721f3049ad616))
* **deps:** update module github.com/sashabaranov/go-openai to v1.17.4 ([15813bc](https://github.com/tbckr/sgpt/commit/15813bc509ad954e083bf72e91aebb86e389619d))
* **deps:** update module github.com/sashabaranov/go-openai to v1.17.5 ([0d07ae8](https://github.com/tbckr/sgpt/commit/0d07ae88f3b8c3c8beaa230fbf5b9910565c7810))
* **deps:** update module github.com/sashabaranov/go-openai to v1.17.6 ([2d97566](https://github.com/tbckr/sgpt/commit/2d97566309f6e4fe9ce3588687cc485362f84f42))
* **deps:** update module github.com/sashabaranov/go-openai to v1.17.7 ([8457051](https://github.com/tbckr/sgpt/commit/845705103ee6602f03feb44046aff26560b664bf))
* **deps:** update module github.com/spf13/cobra to v1.8.0 ([#167](https://github.com/tbckr/sgpt/issues/167)) ([aad7159](https://github.com/tbckr/sgpt/commit/aad71592aae3439dac456921db5886ec3790173e))
* **docs:** config location on MacOS ([#177](https://github.com/tbckr/sgpt/issues/177)) ([f208f49](https://github.com/tbckr/sgpt/commit/f208f491730abf3ac66767e25e30efa0974733f8))

## [2.6.0](https://github.com/tbckr/sgpt/compare/v2.5.1...v2.6.0) (2023-11-01)


### Features

* proxy support ([#164](https://github.com/tbckr/sgpt/issues/164)) ([829a503](https://github.com/tbckr/sgpt/commit/829a503333d59a678af9b6fb1e672c4262136e88))

## [2.5.1](https://github.com/tbckr/sgpt/compare/v2.5.0...v2.5.1) (2023-10-27)


### Bug Fixes

* example personas ([#160](https://github.com/tbckr/sgpt/issues/160)) ([49cdc65](https://github.com/tbckr/sgpt/commit/49cdc6523949f390c720d829a0b35d1b5b62baee))

## [2.5.0](https://github.com/tbckr/sgpt/compare/v2.4.0...v2.5.0) (2023-10-20)


### Features

* added personas for golang, java and python ([#159](https://github.com/tbckr/sgpt/issues/159)) ([f64e7e9](https://github.com/tbckr/sgpt/commit/f64e7e9efe0e2f2ebbc7f6e24ae167f583829481))


### Bug Fixes

* **deps:** update module github.com/sashabaranov/go-openai to v1.16.0 ([8ac1307](https://github.com/tbckr/sgpt/commit/8ac13076b2efec1c416f90f292a3882a2e359704))
* **deps:** update module github.com/spf13/viper to v1.17.0 ([1c6d9f8](https://github.com/tbckr/sgpt/commit/1c6d9f8f3ab8658c8e2bcde363fc722e6e825630))

## [2.4.0](https://github.com/tbckr/sgpt/compare/v2.3.0...v2.4.0) (2023-10-12)


### Features

* override API base url via env var ([#154](https://github.com/tbckr/sgpt/issues/154)) ([90ca04e](https://github.com/tbckr/sgpt/commit/90ca04e71a43edae0b0b89c043c2f74aab031c0a))

## [2.3.0](https://github.com/tbckr/sgpt/compare/v2.2.1...v2.3.0) (2023-10-09)


### Features

* **release:** label "autorelease: published" on success ([bfd7b29](https://github.com/tbckr/sgpt/commit/bfd7b295ba9c21c969a7dd91378b8aaf0c46434d))


### Bug Fixes

* config init writes unnecessary values to config file ([#153](https://github.com/tbckr/sgpt/issues/153)) ([1acacb6](https://github.com/tbckr/sgpt/commit/1acacb6a2be258932cf174a251476749b7cb2f7b))
* **workflow/docs:** use repo token ([66ce7b9](https://github.com/tbckr/sgpt/commit/66ce7b98e8d6ddd3bf2157416d21920b3f620f7d))

## [2.2.1](https://github.com/tbckr/sgpt/compare/v2.2.0...v2.2.1) (2023-10-02)


### Bug Fixes

* **release:** syntax error in label update ([87f70e0](https://github.com/tbckr/sgpt/commit/87f70e07642497b9a8f9b6bdb2e353bf9452c221))

## [2.2.0](https://github.com/tbckr/sgpt/compare/v2.1.2...v2.2.0) (2023-10-02)


### Features

* **release:** automatically add "autorelease: published" label on success ([6c44f1a](https://github.com/tbckr/sgpt/commit/6c44f1ad6d9695803ea9ec7361fbafc459e75626))


### Bug Fixes

* **release:** update internal version info via release please ([47f78c4](https://github.com/tbckr/sgpt/commit/47f78c4add36993f1e2cde22a8f60dfcb776a6ba))

## [2.1.2](https://github.com/tbckr/sgpt/compare/v2.1.1...v2.1.2) (2023-10-02)


### Bug Fixes

* **release:** use PAT to update scoop bucket and homebrew formula ([22f23e1](https://github.com/tbckr/sgpt/commit/22f23e10ec751e874adc72c5dc63819005380f2d))

## [2.1.1](https://github.com/tbckr/sgpt/compare/v2.1.0...v2.1.1) (2023-10-02)


### Bug Fixes

* **release:** use the workflow permissions for pushing to ghcr.io ([3a335d6](https://github.com/tbckr/sgpt/commit/3a335d6589d84abc76507e68524f19a7fca3cfee))

## [2.1.0](https://github.com/tbckr/sgpt/compare/v2.0.0...v2.1.0) (2023-10-02)


### Features

* add clipboard example to doc ([142c858](https://github.com/tbckr/sgpt/commit/142c858442b260fce242776c74b09afbba2b5ed3))
* adds release-please bot for release management ([#136](https://github.com/tbckr/sgpt/issues/136)) ([9235f9b](https://github.com/tbckr/sgpt/commit/9235f9b197f3ccddb7901632246c05d6d03afc0e))
* allow comments in personas ([#142](https://github.com/tbckr/sgpt/issues/142)) ([895b6c3](https://github.com/tbckr/sgpt/commit/895b6c347e379fdff0c9a0d700847c07877a15e1))


### Bug Fixes

* **deps:** update module github.com/sashabaranov/go-openai to v1.15.4 ([6c536dc](https://github.com/tbckr/sgpt/commit/6c536dc99616db504b580b81e2596ece75c65ea3))
