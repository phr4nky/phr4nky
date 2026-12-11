<p align="center">
  <img src="assets/phr4nky-logo.png" alt="phr4nky" width="640">
</p>

# Hey, I'm Frank "phr4nky" Kuhn 👋

I build software, I break software, and I try to stay calm while doing both. 🧘

🌐 Homepage: **[www.p4ck3tz.com](https://www.p4ck3tz.com)** | 📫 Reach me: **g0t@p4ck3tz.com**

---

## 🛠️ What I do

- 🚀 **Serial Entrepreneur** - building and growing companies
- 🧭 **Fractional Executive** - stepping in as a part-time executive where teams need senior servant leadership
- 🔐 **Ethical Hacker & Security Researcher** - finding vulnerabilities before the wrong people do

## 🧰 Tech I enjoy

![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![RxJS](https://img.shields.io/badge/RxJS-B7178C?style=flat-square&logo=reactivex&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Quarkus](https://img.shields.io/badge/Quarkus-4695EB?style=flat-square&logo=quarkus&logoColor=white)
![Spring](https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white)
![AI](https://img.shields.io/badge/AI-8A2BE2?style=flat-square)
![Security](https://img.shields.io/badge/Security-Research-red?style=flat-square&logo=hackaday&logoColor=white)

## ☸️ Off the keyboard

Trying to write code with the same mindset as meditation: attention, patience, and letting go of what doesn't serve.

When I'm not at the keyboard: golfing ⛳, swimming 🏊, running 🏃, reading 📚, and time with my family ❤️.

> *"You only lose what you cling to."* - legacy code included.

## 🔐 Security

Responsible disclosure only. If I found something in your stack, you'll hear it from me first - not from the news.

Published advisories:

- **[thymianofficial/thymian](https://github.com/thymianofficial/thymian)** - [GHSA-w6vc-hxc8-68g7](https://github.com/thymianofficial/thymian/security/advisories/GHSA-w6vc-hxc8-68g7) (high): the WebSocket proxy plugin did not enforce its per-plugin token and listened on all interfaces without an Origin check
- **[thymianofficial/thymian](https://github.com/thymianofficial/thymian)** - [GHSA-cmr7-574j-rm57](https://github.com/thymianofficial/thymian/security/advisories/GHSA-cmr7-574j-rm57) (high): a spec path key starting with a backslash or tab escaped `--target-url`, so requests carrying the authorize hook's credentials went to a host chosen by the spec author
- **[thymianofficial/thymian](https://github.com/thymianofficial/thymian)** - [GHSA-m3jg-q4h4-hxv6](https://github.com/thymianofficial/thymian/security/advisories/GHSA-m3jg-q4h4-hxv6) (medium): in an OpenAPI spec loaded by URL, a `$ref` resolved against an `$id` set to a local path pulled local JSON/YAML files into the spec
- **[thymianofficial/thymian](https://github.com/thymianofficial/thymian)** - [GHSA-mfg6-jmhf-7cmh](https://github.com/thymianofficial/thymian/security/advisories/GHSA-mfg6-jmhf-7cmh) (medium): `$ref` resolution had no base directory, host allowlist or size and time limits, so a spec could read local JSON/YAML files through `../`, fetch internal URLs and hang the run on `/dev/zero`
- **[opf/openproject](https://github.com/opf/openproject)** - [GHSA-hxxx-g3gp-2mmx](https://github.com/opf/openproject/security/advisories/GHSA-hxxx-g3gp-2mmx) (high): the repository URL check accepted relative paths, so a project admin could run commands on the server through an attacker-written git directory
- **[opf/openproject](https://github.com/opf/openproject)** - [GHSA-95w7-p5jc-mq6w](https://github.com/opf/openproject/security/advisories/GHSA-95w7-p5jc-mq6w) (medium): with enforced 2FA, a stale session flag let an attacker who knew a password register their own 2FA device for the victim and log in
- **[opf/openproject](https://github.com/opf/openproject)** - [GHSA-ppmw-74cv-cr98](https://github.com/opf/openproject/security/advisories/GHSA-ppmw-74cv-cr98) (medium): `edit_own_work_package_comments` (Reader role) allowed deleting and adding attachments on other users' work package comments
- **[ba-itsys/keycloak-extension-bundid](https://github.com/ba-itsys/keycloak-extension-bundid)** - [GHSA-qvw5-q34g-j7p2](https://github.com/ba-itsys/keycloak-extension-bundid/security/advisories/GHSA-qvw5-q34g-j7p2) (medium): the requested level of assurance (STORK level) was not checked against the SAML response, so a login with a lower level was accepted
- **[ba-itsys/keycloak-extension-bundid](https://github.com/ba-itsys/keycloak-extension-bundid)** - [GHSA-3r3j-mx23-j5jj](https://github.com/ba-itsys/keycloak-extension-bundid/security/advisories/GHSA-3r3j-mx23-j5jj) (low): a race condition in `BundIdProtocolMapper` leaked identity claims across users

## 🤝 Open source contributions 2026

Merged upstream:

- **[angular/angular](https://github.com/angular/angular)** - [use the custom Sanitizer for URLs in i18n attributes](https://github.com/angular/angular/pull/72035)
- **[angular/angular](https://github.com/angular/angular)** - [normalize the exponent when rounding carries in exponential notation](https://github.com/angular/angular/pull/72044)
- **[ruby/ruby](https://github.com/ruby/ruby)** - [reject non-Regexp classes for user class Regexp in `Marshal.load`](https://github.com/ruby/ruby/pull/19865)
- **[ruby/ruby](https://github.com/ruby/ruby)** - [range-check rlimit values before fork](https://github.com/ruby/ruby/pull/19867)
- **[quarkusio/quarkus](https://github.com/quarkusio/quarkus)** - [continue a Qute `#if` condition after an `&&` short-circuit](https://github.com/quarkusio/quarkus/pull/58416)
- **[eu-digital-identity-wallet/eudi-lib-jvm-openid4vp-kt](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vp-kt)** - [fix `verifier_info` handling in the JWS header of multi-signed DC API requests](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vp-kt/pull/534)
- **[eu-digital-identity-wallet/eudi-lib-jvm-openid4vp-kt](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vp-kt)** - [fix client prefix matching in multi-signed DC API requests](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vp-kt/pull/538)
- **[eu-digital-identity-wallet/eudi-lib-jvm-openid4vp-kt](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vp-kt)** - [report verifier rejections with a non-JSON body as `Rejected`](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vp-kt/pull/544)
- **[coralogix/ng-native](https://github.com/coralogix/ng-native)** - [keep streamed numbered lists and paragraphs whole while content is still arriving](https://github.com/coralogix/ng-native/pull/1895)
- **[coralogix/ng-native](https://github.com/coralogix/ng-native)** - [give each markdown block a key of its own when blocks change](https://github.com/coralogix/ng-native/pull/2019)
- **[coralogix/ng-native](https://github.com/coralogix/ng-native)** - [keep a `light-dark()` rule's place in the cascade](https://github.com/coralogix/ng-native/pull/2021)
- **[coralogix/ng-native](https://github.com/coralogix/ng-native)** - [give the routes above a presented page their own params](https://github.com/coralogix/ng-native/pull/2022)
- **[coralogix/ng-native](https://github.com/coralogix/ng-native)** - [copy presented pages again after the routes are reset](https://github.com/coralogix/ng-native/pull/2023)
- **[coralogix/ng-native](https://github.com/coralogix/ng-native)** - [keep AsyncStorage data on the desktop when the file or a merged value cannot be read](https://github.com/coralogix/ng-native/pull/2024)
- **[coralogix/ng-native](https://github.com/coralogix/ng-native)** - [cache an expo-image response only once it decodes as an image on macOS](https://github.com/coralogix/ng-native/pull/2025)
- **[coralogix/ng-native](https://github.com/coralogix/ng-native)** - [take kept update assets in a loop rather than by recursion](https://github.com/coralogix/ng-native/pull/2026)
- **[meta/buck2](https://github.com/meta/buck2)** - [pass non-diagnostic JSON on rustc's stderr through](https://github.com/meta/buck2/pull/1661)
- **[meta/buck2](https://github.com/meta/buck2)** - [keep build script stdout that is not UTF-8 or comes before a failure](https://github.com/meta/buck2/pull/1662)
- **[meta/buck2](https://github.com/meta/buck2)** - [pass `-Cunsafe-allow-abi-mismatch` to build scripts only with a sanitizer](https://github.com/meta/buck2/pull/1670)
- **[meta/buck2](https://github.com/meta/buck2)** - [give build scripts every cfg as `CARGO_CFG_*`, as Cargo does](https://github.com/meta/buck2/pull/1671)
- **[meta/buck2](https://github.com/meta/buck2)** - [always set `OPT_LEVEL` for build scripts](https://github.com/meta/buck2/pull/1669)
- **[meta/buck2](https://github.com/meta/buck2)** - [keep the library path in `/WHOLEARCHIVE` in the MSVC linker wrapper](https://github.com/meta/buck2/pull/1655)
- **[meta/buck2](https://github.com/meta/buck2)** - [track headers of clang-cl compiles with `/showIncludes`](https://github.com/meta/buck2/pull/1656)
- **[meta/buck2](https://github.com/meta/buck2)** - [only pass `-Wa,--debug-prefix-map` to GCC in `remap_cwd`](https://github.com/meta/buck2/pull/1663)
- **[meta/buck2](https://github.com/meta/buck2)** - [track the prefix header in dep files of clang compiles](https://github.com/meta/buck2/pull/1665)
- **[meta/buck2](https://github.com/meta/buck2)** - [unescape `#` and `$` in makefile dep files](https://github.com/meta/buck2/pull/1657)
- **[meta/buck2](https://github.com/meta/buck2)** - [exclude archive members by name, not as tar globs](https://github.com/meta/buck2/pull/1666)
- **[meta/buck2](https://github.com/meta/buck2)** - [make the bytecode path in `compile.py` independent of the environment](https://github.com/meta/buck2/pull/1659)
- **[meta/buck2](https://github.com/meta/buck2)** - [generate console scripts for every entry point form in `extract.py`](https://github.com/meta/buck2/pull/1660)
- **[meta/buck2](https://github.com/meta/buck2)** - [skip empty `PYTHONWARNINGS` entries in the inplace launcher](https://github.com/meta/buck2/pull/1667)
- **[meta/buck2](https://github.com/meta/buck2)** - [keep a failed subtest's status when a later skip is reported](https://github.com/meta/buck2/pull/1658)
- **[meta/buck2](https://github.com/meta/buck2)** - [write `Metadata-Version` in wheel `METADATA`](https://github.com/meta/buck2/pull/1668)
- **[meta/buck2](https://github.com/meta/buck2)** - [extract `exploded_zip` files that are in a read-only directory](https://github.com/meta/buck2/pull/1672)
- **[meta/buck2](https://github.com/meta/buck2)** - [extract `exploded_zip` symlinks whose directory has no entry](https://github.com/meta/buck2/pull/1673)
- **[rust-lang/cargo](https://github.com/rust-lang/cargo)** - [don't double count hardlinks when actually cleaning](https://github.com/rust-lang/cargo/pull/17805)
- **[rust-lang/cargo](https://github.com/rust-lang/cargo)** - [skip a UTF-8 BOM before parsing the frontmatter of a cargo script](https://github.com/rust-lang/cargo/pull/17806)

Fixed upstream from my reports:

- **[openai/openai-go](https://github.com/openai/openai-go)** - [preserve `bytes.Reader` offsets across request retries](https://github.com/openai/openai-go/pull/1384), from my reproduction and fix suggestion in [#1260](https://github.com/openai/openai-go/issues/1260)
- **[openai/openai-go](https://github.com/openai/openai-go)** - [wait out `Retry-After` past the per-attempt timeout](https://github.com/openai/openai-go/pull/1385), from my report, fix and regression tests in [#1258](https://github.com/openai/openai-go/issues/1258)
- **[openai/terraform-provider-openai](https://github.com/openai/terraform-provider-openai)** - [preserve project model permissions on destroy](https://github.com/openai/terraform-provider-openai/pull/190)
- **[aws-samples/aws-site-to-site-vpn-private-ip-vpn](https://github.com/aws-samples/aws-site-to-site-vpn-private-ip-vpn)** - [remove account-wide S3 access from the test instance role](https://github.com/aws-samples/aws-site-to-site-vpn-private-ip-vpn/pull/20), reported through the AWS Vulnerability Disclosure Program
