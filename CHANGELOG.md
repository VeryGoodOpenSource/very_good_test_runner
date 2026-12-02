# 0.3.0 

- chore: tighten dependencies ([#29](https://github.com/VeryGoodOpenSource/very_good_test_runner/pull/29))

# 0.2.0

- ci: use semantic-pull-request workflow ([#8](https://github.com/VeryGoodOpenSource/very_good_test_runner/pull/8))
- ci: add dependabot ([#9](https://github.com/VeryGoodOpenSource/very_good_test_runner/pull/9))
- feat!: update workflows, add spellcheck, update very_good_analysis ([#16](https://github.com/VeryGoodOpenSource/very_good_test_runner/pull/16))
- feat!: Update Dart to 3.0.0 ([#20](https://github.com/VeryGoodOpenSource/very_good_test_runner/pull/20))

# [0.1.2](https://github.com/VeryGoodOpenSource/very_good_test_runner/compare/v0.1.1...v0.1.2) (2022-05-05)

### Features

- add ExitTestEvent to indicate the process has exited ([#6](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/6)) ([8f37fbd](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/8f37fbde9dafaef5702b75c8aad06e4fdca0d015))

## [0.6.0](https://github.com/VeryGoodOpenSource/very_good_test_runner/compare/v0.5.0...v0.6.0) (2026-12-02)


### Features

* ensure test process exits when stream is cancelled ([#70](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/70)) ([98954b7](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/98954b7e5a65a78405108d9cb26ea8bfdaf4c135))
* upgrade to Dart 3.14.0 ([#75](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/75)) ([2a20689](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/2a20689fc67fd0c27afea73e490f8e206797c74d)), closes [#73](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/73)
* upgrade very_good_analysis to ^11.1.0 ([#80](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/80)) ([411cac6](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/411cac648edf4b494a02be6655f0cde59c4e1a77)), closes [#78](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/78)


### Bug Fixes

* emit exit event when pipes close before the process exits ([#74](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/74)) ([b7007e5](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/b7007e595c8cba0fbe1e2dff959103aaeccbf512))
* ignore flutter startup lock notice on stderr ([#76](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/76)) ([b2966ec](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/b2966ec1208eb0e2890311a861a7e29b5b769795))


### Miscellaneous Chores

* bump unicoder.yaml to Flutter 3.50 ([#79](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/79)) ([fcb0b06](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/fcb0b06a37fdb2f879751a1a4b293f1186a0a677))

## [0.5.0](https://github.com/VeryGoodOpenSource/very_good_test_runner/compare/v0.4.0...v0.5.0) (2026-11-05)


### Features

* **deps:** upgrade to Dart 3.13 ([#57](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/57)) ([be76ed7](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/be76ed7cebdd2082b7299d7a46e73edbe846b0fa))


### Bug Fixes

* drain stdout/stderr and close stream when test process exits ([#68](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/68)) ([3041e9f](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/3041e9fa0f8910e340a1af18ddc43f9f893e0d72))
* parse test events split across stdout chunks ([#66](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/66)) ([bba7cfd](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/bba7cfd3e9ca4b6d5135688e19e98f100d80e723))


### Miscellaneous Chores

* add unicoder.yaml with VGV preset ([#60](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/60)) ([3a25fc4](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/3a25fc4675dbbda6f07a01110e8d0d825baeef3c))
* **deps:** bump very_good_analysis from 10.3.0 to 11.0.0 ([#58](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/58)) ([4731f74](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/4731f747407d1b5b017ebdd8328c3eddb4d3d1fc))

## [0.4.0](https://github.com/VeryGoodOpenSource/very_good_test_runner/compare/v0.3.0...v0.4.0) (2026-08-06)


### Features

* upgrade to Dart 3.12 ([#46](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/46)) ([a8c75a6](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/a8c75a620cb3bf841b001c54e5d0677d3878c008)), closes [#45](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/45)


### Bug Fixes

* address issue [#41](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/41) ([#44](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/44)) ([0aef48d](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/0aef48d4a090d9b5131806d23fd5f2c4dd0f90a9))


### Miscellaneous Chores

* **deps:** bump very_good_analysis from 6.0.0 to 7.0.0 ([#35](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/35)) ([a2ac230](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/a2ac2304aa1936f8b2f5290cf9bac422cc15a7bc))
* **deps:** bump very_good_analysis from 7.0.0 to 10.0.0 ([#39](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/39)) ([2648c1e](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/2648c1e6c9dcdad486ae52bffd890c7ddb1fd97e))
* upgrade very_good_analysis to 10.3.0 ([#49](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/49)) ([0ad1977](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/0ad1977f50dec11d1a2498e24687a4829cf07ef5)), closes [#48](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/48)

## [0.1.1](https://github.com/VeryGoodOpenSource/very_good_test_runner/compare/v0.1.0...v0.1.1) (2022-03-09)

### Bug Fixes

- README logo order ([aaba957](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/aaba957d3bc6739e7d7314cdb8a0dd1fae5e696d))

# [0.1.0](https://github.com/VeryGoodOpenSource/very_good_test_runner/compare/3001cef12ee5fb5c52a1652ff24209037a225ece...v0.1.0) (2022-03-09)

### Features

- add dartTest ([#3](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/3)) ([10336d2](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/10336d2bce2fbb0e19d85d636737dcc7b92b8e77))
- add flutterTest ([#2](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/2)) ([4db0c6b](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/4db0c6b0da2d99acad0582a33b8e5885bdc6bf36))
- export TestEvents ([#1](https://github.com/VeryGoodOpenSource/very_good_test_runner/issues/1)) ([1de845a](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/1de845a0f6ce3fcbdfc77d10f76fe38f4c77a858))
- generate package via very_good_cli 🦄 ([3001cef](https://github.com/VeryGoodOpenSource/very_good_test_runner/commit/3001cef12ee5fb5c52a1652ff24209037a225ece))
