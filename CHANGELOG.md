# Changelog

# [3.0.0](https://github.com/clarin-eric/fcs-simple-endpoint/releases/tag/FCSSimpleEndpoint-3.0.0) - 2026-11-26

Breaking change for migration to `jakarta`. Moves minimum Java version to Java 11.

- Changes:
  - **Breaking**: Move `javax` servlet imports to `jakarta`
  - **Breaking**: Set Java 11 for `release` in `maven-compiler-plugin` (drop `source`/`target`)

- Dependencies:
  - **Breaking**: Bump `eu.clarin.sru:sru-server` to `2.0.0`
  - Bump `eu.clarin.sru.fcs:fcs-ql` to `3.1.1`
  - Bump `org.slf4j` to `2.0.20`
  - Bump `org.bouncycastle:bcprov-jdk18on` to `1.87`
  - Bump `com.auth0:java-jwt` to `4.6.2`, `com.auth0:jwks-rsa` to `0.24.2`
  - Bump all maven plugin dependencies

# [2.1.1](https://github.com/clarin-eric/fcs-simple-endpoint/releases/tag/FCSSimpleEndpoint-2.1.1) - 2026-09-04

- Bug Fixes:
  - Add missing `grammar` field type (LexFCS 1.0)

# [2.1.0](https://github.com/clarin-eric/fcs-simple-endpoint/releases/tag/FCSSimpleEndpoint-2.1.0) - 2026-09-04

- Additions:
  - Add support for LexFCS 1.0
    - Add new standard `CAP_LEXICAL_SEARCH_V1_0` constant for Lexical Search capability
    - Add and update lexical search field types
    - Add `X_FCS_LEX_FIELDS_KEY` and `X_FCS_LEX_FIELDS_SEPARATOR` request parameter constants

- Changes:
  - Reformat `pom.xml`
  - Add missing `release` configuration for compiler plugin, pom jar packaging
  - Add CLARIN nexus repository to pom repositories
  - Deprecate `CAP_LEX_SEARCH`!

- Bug Fixes:
  - Strict check for known query types of `ExampleQuery` elements in the endpoint description (`SimpleEndpointDescriptionParser`). (valid: `cql`/`fcs`/`lex`)

- Dependencies:
  - Bump `eu.clarin.sru:sru-server` to `1.14.0`
  - Bump `eu.clarin.sru.fcs:fcs-ql` to `3.1.0`
  - Bump `org.slf4j` to `2.0.18`
  - Bump `org.bouncycastle:bcprov-jdk18on` to `1.85.2`
  - Bump `com.auth0:java-jwt` to `4.6.0`, `com.auth0:jwks-rsa` to `0.24.1`
  - Bump all maven plugin dependencies (pin in `<pluginManagement/>`)

# [2.0.0](https://github.com/clarin-eric/fcs-simple-endpoint/releases/tag/FCSSimpleEndpoint-2.0.0) - 2025-11-17

- Changes:
  - **BREAKING**: Move `QueryParser` and related classed to [`fcs-ql`](https://github.com/clarin-eric/fcs-ql) dependency. See [Changelog](https://github.com/clarin-eric/fcs-ql/blob/main/CHANGELOG.md#300---2025-06-30) for more details on namespace changes.
    - `eu.clarin.sru.server.fcs.parser.*` → `eu.clarin.sru.fcs.qlparser.fcs.*` (FCS-QL)
    - `eu.clarin.sru.server.fcs.parser_lex.*` → `eu.clarin.sru.fcs.qlparser.lex.*` (LexCQL)
    - `eu.clarin.sru.server.fcs.parser*.QueryParserException` → `eu.clarin.sru.fcs.qlparser.QueryParserException`
  - Add support for `ExampleQuery` element for `Resource`s in the `EndpointDescription`

- Dependencies:
  - Bump [`fcs-ql`](https://github.com/clarin-eric/fcs-ql) to `3.0.0` (`QueryParser` move and refactoring)

# [1.11.2](https://github.com/clarin-eric/fcs-simple-endpoint/releases/tag/FCSSimpleEndpoint-1.11.2) - 2025-04-16

- Dependencies:
  - Bump [`fcs-ql`](https://github.com/clarin-eric/fcs-ql) to `2.0.1` (fix NOT expression nesting)

# [1.11.1](https://github.com/clarin-eric/fcs-simple-endpoint/releases/tag/FCSSimpleEndpoint-1.11.1) - 2025-04-16

- Bug Fixes:
  - Add `]` and `}` escaped special regular expression characters to FCS-QL QueryParser. (changes due to [1.11.0](#1110---2025-04-16))

# [1.11.0](https://github.com/clarin-eric/fcs-simple-endpoint/releases/tag/FCSSimpleEndpoint-1.11.0) - 2025-04-16

- Changes:
  - Some internal code cleanup

- Dependencies:
  - **BREAKING** Bump [`fcs-ql`](https://github.com/clarin-eric/fcs-ql) to `2.0.0` (changes and fixes to FCS-QL syntax)

# [1.10.0](https://github.com/clarin-eric/fcs-simple-endpoint/releases/tag/FCSSimpleEndpoint-1.10.0) - 2025-04-15

- Dependencies:
  - **BREAKING** Bump `javax.servlet` to `javax.servlet-api:4.0.1` (see [issue](https://github.com/clarin-eric/fcs-simple-endpoint/issues/4))
  - Bump [`sru-server`](https://github.com/clarin-eric/fcs-sru-server) to `1.13.0` 

# [1.9.1](https://github.com/clarin-eric/fcs-simple-endpoint/releases/tag/FCSSimpleEndpoint-1.9.1) - 2025-04-15

- Bug Fixes:
  - Fixed Java 8 version code compatibility

- Changes:
  - Strict Java 8 version check by using strict [maven compile release configuration](https://maven.apache.org/plugins/maven-compiler-plugin/examples/set-compiler-release.html), fails when code uses newer features!

# [1.9.0](https://github.com/clarin-eric/fcs-simple-endpoint/releases/tag/FCSSimpleEndpoint-1.9.0) - 2025-04-04

- Additions:
  - Add support for new LexFCS extension:
    - Define Lex field types, lex capability
    - LexCQL query parser (`.parser_lex` subpackage), Data View writer + helper
    - Integrate Lex (fields) support into whole machinery, e.g., register `LexCQLQueryParser` by default, support in `SimpleEndpointDescriptionParser` and `SimpleEndpointSearchEngineBase`

- Changes:
  - Reuse existing SRU constants instead of declaring them again.
  - Update a few copyright notices in source file headers.
  - Add `https://clarin-eric.github.io/fcs-ql/apidocs/` (fcs-ql) to `mvn site` javadocs report

- Dependencies:
  - Bump [`fcs-ql`](https://github.com/clarin-eric/fcs-ql) to `1.0.0`
  - Bump [`sru-server`](https://github.com/clarin-eric/fcs-sru-server) to `1.12.0`
  - Bump `org.bouncycastle` to `1.80`
  - Bump `com.auth0:java-jwt` to `4.5.0`
  - Bump `org.slf4j` to `2.0.17`
  - Bump Maven build plugin versions

# [1.8.0](https://github.com/clarin-eric/fcs-simple-endpoint/releases/tag/FCSSimpleEndpoint-1.8.0) - 2024-12-06

- Additions:
  - Add `EndpointDescription#getResource`, `SimpleEndpointDescription#getResourcePids` helper functions
  - Add `authenticated-search` capability
  - Add `<AvailabilityRestriction>` support (serialization, enum, field in `ResourceInfo`)
  - Add functions to `AuthenticationProvider` to load keys from any InputStream
  - Add support for JWT Issuer claim verification
    - New `web.xml` parameter: `eu.clarin.sru.server.fcs.authentication.issuer.<key-id>`
  - Add support for [JWKS](https://auth0.com/docs/secure/tokens/json-web-tokens/json-web-key-sets) public key configuration (used to verify JWT authentication headers)
    - New `web.xml` parameter: `eu.clarin.sru.server.fcs.authentication.jwks.<key-id>`
    - requires FCS clients (JWT Issuers) to be publicly available with a JWKS endpoint at `https://<fcs-client>/.well-known/jwks.json` with a **single** public RSA key!

- Changes:
  - Change visibility of a few useful FCS constants for library users (capability URLs, SRU FCS request extension parameters)
  - Fix breaking change due to `fcs-sru-server:1.11.0` interface change

- Dependencies:
  - Bump [`sru-server`](https://github.com/clarin-eric/fcs-sru-server) to `1.11.0`
  - Bump `org.slf4j` to `2.0.16`
  - Change `org.slf4j:slf4j-log4j12` to `org.slf4j:slf4j-reload4j`
  - Bump `org.bouncycastle:bcprov-ext-jdk15on` to `org.bouncycastle:bcprov-jdk18on:1.79`
  - Bump `com.auth0:java-jwt` to `4.4.0`
  - Add `com.auth0:jwks-rsa:0.22.1` (JWKS, for public RSA key retrieval)

# [1.7.0](https://github.com/clarin-eric/fcs-simple-endpoint/releases/tag/FCSSimpleEndpoint-1.7.0) - 2024-02-02

- Additions:
  - Add support for `<Institution>` element to `<Resource>`s in `<EndpointDescription>`.
  - Add [Github Pages](https://clarin-eric.github.io/fcs-simple-endpoint/) with [JavaDoc](https://clarin-eric.github.io/fcs-simple-endpoint/project-reports.html)
  - Add Changelog document

- Bug Fixes:
  - Typos

- Dependencies:
  - Bump [`sru-server`](https://github.com/clarin-eric/fcs-sru-server) to `1.10.0`
  - Add `maven-release-plugin`
  - Bump Maven build plugin versions
  - Bump `org.slf4j` to `1.7.36`
  - Bump `com.auth0:java-jwt` to `3.19.4`

- General:
  - Cleanup, whitespaces, copyright

For older changes, see commit history at [https://github.com/clarin-eric/fcs-simple-endpoint/commits/main/](https://github.com/clarin-eric/fcs-simple-endpoint/commits/main/?after=7ae7147468decda43891311aae8925033e12ae2d+0&branch=main&qualified_name=refs%2Fheads%2Fmain)