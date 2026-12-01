# Changelog

## [5.5.1](https://github.com/articulate/docker-bootstrap/compare/v5.5.0...v5.5.1) (2026-12-01)


### Dependency Updates

* update gomod dependencies ([#360](https://github.com/articulate/docker-bootstrap/issues/360)) ([c0ab82f](https://github.com/articulate/docker-bootstrap/commit/c0ab82f8325575c91919ef02058f37b33202c7a3))
* update hashicorp ([#361](https://github.com/articulate/docker-bootstrap/issues/361)) ([3dbd7cf](https://github.com/articulate/docker-bootstrap/commit/3dbd7cfe24be30e8b3d8392e88f967d0c037129d))

## [5.5.0](https://github.com/articulate/docker-bootstrap/compare/v5.4.4...v5.5.0) (2026-11-05)


### Features

* warn when a loaded env var is overwritten or shadowed ([#356](https://github.com/articulate/docker-bootstrap/issues/356)) ([ffa1f4e](https://github.com/articulate/docker-bootstrap/commit/ffa1f4ee28c8c8c760cd8b424e63c10008a64a7f))


### Dependency Updates

* drop unused consul/api v2 requirement ([#357](https://github.com/articulate/docker-bootstrap/issues/357)) ([644feeb](https://github.com/articulate/docker-bootstrap/commit/644feeb1371c69ff36808b8b43a7c1393cbb584d))
* update gomod dependencies ([#350](https://github.com/articulate/docker-bootstrap/issues/350)) ([c7e93d3](https://github.com/articulate/docker-bootstrap/commit/c7e93d317ff1425fc132088aa9238ff19d5c63d7))
* update hashicorp ([#351](https://github.com/articulate/docker-bootstrap/issues/351)) ([30e94d2](https://github.com/articulate/docker-bootstrap/commit/30e94d227d7185ee8e679fac653b011b391c032d))

## [5.4.4](https://github.com/articulate/docker-bootstrap/compare/v5.4.3...v5.4.4) (2026-10-28)


### Dependency Updates

* update module github.com/go-jose/go-jose/v4 to v4.1.6 [security] ([#345](https://github.com/articulate/docker-bootstrap/issues/345)) ([ba3144b](https://github.com/articulate/docker-bootstrap/commit/ba3144b90f3ec5f60221247973c77a23bddb333d))

## [5.4.3](https://github.com/articulate/docker-bootstrap/compare/v5.4.2...v5.4.3) (2026-10-01)


### Dependency Updates

* bump github.com/hashicorp/consul/api from 1.34.4 to 1.34.5 in the hashicorp group ([#337](https://github.com/articulate/docker-bootstrap/issues/337)) ([2ec5820](https://github.com/articulate/docker-bootstrap/commit/2ec58201892fbc1015eb09e1ec1379a1f3748745))

## [5.4.2](https://github.com/articulate/docker-bootstrap/compare/v5.4.1...v5.4.2) (2026-09-01)


### Dependency Updates

* bump github.com/hashicorp/consul/api from 1.34.3 to 1.34.4 in the hashicorp group ([#333](https://github.com/articulate/docker-bootstrap/issues/333)) ([c1dc6f6](https://github.com/articulate/docker-bootstrap/commit/c1dc6f64ba6c76a307122ce045c3cc226ca1ce57))
* bump github.com/stretchr/testify from 1.11.1 to 1.12.1 in the dev group ([#336](https://github.com/articulate/docker-bootstrap/issues/336)) ([3f2e6f0](https://github.com/articulate/docker-bootstrap/commit/3f2e6f07cef529155ec32bed2956800d1637b4a7))

## [5.4.1](https://github.com/articulate/docker-bootstrap/compare/v5.4.0...v5.4.1) (2026-06-02)


### Dependency Updates

* bump github.com/hashicorp/consul/api from 1.34.2 to 1.34.3 in the hashicorp group across 1 directory ([#317](https://github.com/articulate/docker-bootstrap/issues/317)) ([ea4adda](https://github.com/articulate/docker-bootstrap/commit/ea4adda3df164fc1b89d480a419390b242d26557))

## [5.4.0](https://github.com/articulate/docker-bootstrap/compare/v5.3.6...v5.4.0) (2026-05-18)


### Features

* add PR triage workflow ([#314](https://github.com/articulate/docker-bootstrap/issues/314)) ([1ae89ab](https://github.com/articulate/docker-bootstrap/commit/1ae89ab93f3fba13a167ac313c7928a55dd22c37))


### Dependency Updates

* bump github.com/hashicorp/consul/api from 1.33.7 to 1.34.2 in the hashicorp group ([#312](https://github.com/articulate/docker-bootstrap/issues/312)) ([52d706e](https://github.com/articulate/docker-bootstrap/commit/52d706eeff46ac65a2d777c9e541651850217f9e))

## [5.3.6](https://github.com/articulate/docker-bootstrap/compare/v5.3.6-beta...v5.3.6) (2026-04-28)


### Miscellaneous

* **release:** promote to stable ([#309](https://github.com/articulate/docker-bootstrap/issues/309)) ([7611162](https://github.com/articulate/docker-bootstrap/commit/761116212b900630f08d1c4c6777ccbf7e1fa607))

## [5.3.6-beta](https://github.com/articulate/docker-bootstrap/compare/v5.3.5...v5.3.6-beta) (2026-04-22)


### Refactors

* **env:** use os.Setenv for run ([#304](https://github.com/articulate/docker-bootstrap/issues/304)) ([ddaebcc](https://github.com/articulate/docker-bootstrap/commit/ddaebcc3b5d0b589898b34e85e9a68627b67f556))

## [5.3.5](https://github.com/articulate/docker-bootstrap/compare/v5.3.4...v5.3.5) (2026-04-21)


### Bug Fixes

* **env:** escape newlines in environment variable values ([#302](https://github.com/articulate/docker-bootstrap/issues/302)) ([9c12e24](https://github.com/articulate/docker-bootstrap/commit/9c12e246efcc366556b5ec62fb78ece11cae975c))

## [5.3.4](https://github.com/articulate/docker-bootstrap/compare/v5.3.3...v5.3.4) (2026-04-20)


### Bug Fixes

* **env:** escape newlines in environment variable values ([#300](https://github.com/articulate/docker-bootstrap/issues/300)) ([de4200d](https://github.com/articulate/docker-bootstrap/commit/de4200d1dfa7b95202583f4e4ad5d1201364df92))

## [5.3.3](https://github.com/articulate/docker-bootstrap/compare/v5.3.2...v5.3.3) (2026-04-13)


### Dependency Updates

* bump the hashicorp group with 4 updates ([#298](https://github.com/articulate/docker-bootstrap/issues/298)) ([97e740a](https://github.com/articulate/docker-bootstrap/commit/97e740a8acd50184be2fb196b06e6619faaee2f5))

## [5.3.2](https://github.com/articulate/docker-bootstrap/compare/v5.3.1...v5.3.2) (2026-03-09)


### Dependency Updates

* bump github.com/samber/lo from 1.51.0 to 1.52.0 ([#292](https://github.com/articulate/docker-bootstrap/issues/292)) ([17ca15c](https://github.com/articulate/docker-bootstrap/commit/17ca15ceeb61e41e0c18cdf913a6b5a537f5e23e))
* bump the hashicorp group with 3 updates ([#291](https://github.com/articulate/docker-bootstrap/issues/291)) ([19c0274](https://github.com/articulate/docker-bootstrap/commit/19c0274810e3fbeee6964a616800268590f7d1f7))

## [5.3.1](https://github.com/articulate/docker-bootstrap/compare/v5.3.0...v5.3.1) (2025-10-06)


### Dependency Updates

* bump the hashicorp group with 2 updates ([#288](https://github.com/articulate/docker-bootstrap/issues/288)) ([7552545](https://github.com/articulate/docker-bootstrap/commit/755254552788073ad8b0ce244b23ba4d340f6776))

## [5.3.0](https://github.com/articulate/docker-bootstrap/compare/v5.2.2...v5.3.0) (2025-09-16)


### Features

* **env:** expanded env vars that are not found should be retained ([#285](https://github.com/articulate/docker-bootstrap/issues/285)) ([c043140](https://github.com/articulate/docker-bootstrap/commit/c04314045f149c38259adb9c4922fa4eafbafe45))

## [5.2.2](https://github.com/articulate/docker-bootstrap/compare/v5.2.1...v5.2.2) (2025-09-02)


### Dependency Updates

* bump github.com/stretchr/testify from 1.10.0 to 1.11.1 ([#283](https://github.com/articulate/docker-bootstrap/issues/283)) ([7959e02](https://github.com/articulate/docker-bootstrap/commit/7959e0202adfde24f7bb6ffc4584abd026d1bcab))

## [5.2.1](https://github.com/articulate/docker-bootstrap/compare/v5.2.0...v5.2.1) (2025-07-07)


### Dependency Updates

* bump github.com/samber/lo from 1.50.0 to 1.51.0 ([#280](https://github.com/articulate/docker-bootstrap/issues/280)) ([d9756da](https://github.com/articulate/docker-bootstrap/commit/d9756dadc6b2d482bbce2f627f8e927f1986ba70))
* bump the hashicorp group across 1 directory with 4 updates ([#279](https://github.com/articulate/docker-bootstrap/issues/279)) ([5a1e601](https://github.com/articulate/docker-bootstrap/commit/5a1e601eeebcabae4124eb2884e39e7a95548046))

## [5.2.0](https://github.com/articulate/docker-bootstrap/compare/v5.1.1...v5.2.0) (2025-06-03)


### Features

* add darwin build ([#277](https://github.com/articulate/docker-bootstrap/issues/277)) ([02d2778](https://github.com/articulate/docker-bootstrap/commit/02d27786a150f37bf20678d5b02e2d7b8bd84bc9))

## [5.1.1](https://github.com/articulate/docker-bootstrap/compare/v5.1.0...v5.1.1) (2025-05-13)


### Dependency Updates

* bump github.com/samber/lo from 1.49.1 to 1.50.0 ([#272](https://github.com/articulate/docker-bootstrap/issues/272)) ([0c8a43f](https://github.com/articulate/docker-bootstrap/commit/0c8a43f3f3247bb7a368bae50d9e6bed87748dfe))

## [5.1.0](https://github.com/articulate/docker-bootstrap/compare/v5.0.3...v5.1.0) (2025-04-15)


### Features

* upgrade golangci-lint to v2 ([#266](https://github.com/articulate/docker-bootstrap/issues/266)) ([785e1e4](https://github.com/articulate/docker-bootstrap/commit/785e1e4437ff6a09277a7118bcab804107e65961))


### Dependency Updates

* bump the hashicorp group with 4 updates ([#262](https://github.com/articulate/docker-bootstrap/issues/262)) ([ac54d19](https://github.com/articulate/docker-bootstrap/commit/ac54d19d354d38bb700a1918c2e8094a709766dc))

## [5.0.3](https://github.com/articulate/docker-bootstrap/compare/v5.0.2...v5.0.3) (2025-03-31)


### Bug Fixes

* **goreleaser:** disable upx ([#263](https://github.com/articulate/docker-bootstrap/issues/263)) ([56ff284](https://github.com/articulate/docker-bootstrap/commit/56ff2846ea266730179e626e2f6185fa60c5411a))

## [5.0.2](https://github.com/articulate/docker-bootstrap/compare/v5.0.1...v5.0.2) (2025-02-19)


### Dependency Updates

* bump github.com/samber/lo from 1.47.0 to 1.49.1 ([#256](https://github.com/articulate/docker-bootstrap/issues/256)) ([e68e002](https://github.com/articulate/docker-bootstrap/commit/e68e002a1fd7d5248e4949c96c3c4eaa6297af5d))

## [5.0.1](https://github.com/articulate/docker-bootstrap/compare/v5.0.0...v5.0.1) (2025-01-09)


### Dependency Updates

* bump github.com/hashicorp/consul/api from 1.30.0 to 1.31.0 in the hashicorp group ([#253](https://github.com/articulate/docker-bootstrap/issues/253)) ([8fd8b92](https://github.com/articulate/docker-bootstrap/commit/8fd8b92b72f968ed852e40c4c1803e3e3cf3726c))

## [5.0.0](https://github.com/articulate/docker-bootstrap/compare/v4.2.1...v5.0.0) (2024-12-17)


### ⚠ BREAKING CHANGES

* **vault:** remove Vault auth support for ENCRYPTED_VAULT_TOKEN

### Features

* **vault:** remove support for ENCRYPTED_VAULT_TOKEN ([#251](https://github.com/articulate/docker-bootstrap/issues/251)) ([1837d21](https://github.com/articulate/docker-bootstrap/commit/1837d21bafcecf715ae8e3fff428e70f21a1b8a3))
