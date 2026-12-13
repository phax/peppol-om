# peppol-om

<!-- ph-badge-start -->
[![Sonatype Central](https://maven-badges.sml.io/sonatype-central/com.helger.peppol/peppol-om-parent-pom/badge.svg)](https://maven-badges.sml.io/sonatype-central/com.helger.peppol/peppol-om-parent-pom/)
[![javadoc](https://javadoc.io/badge2/com.helger.peppol/peppol-om-testfiles/javadoc.svg)](https://javadoc.io/doc/com.helger.peppol/peppol-om-testfiles)

> If this project saved you some time or made your day a little easier, a star would mean a lot — it helps others find it too.
<!-- ph-badge-end -->

Peppol specific stuff for Oman (OM)

peppol-om is part of my Peppol solution stack. See https://github.com/phax/peppol for other components and libraries in that area.

This contains a set of Java libraries.
They are licensed under the Apache 2.0 license.
The minimum requirement is Java 17.

The backing specifications are:
* TDD OM: https://docs.peppol.eu/poac/om/om-tdd/
* PINT OM: https://docs.peppol.eu/poac/om/pint-om/
* Solution architecture: https://openpeppol.atlassian.net/wiki/spaces/PO/pages/5245304839/Peppol+Oman+-+architecture

# Submodules

This project consists of the following submodules (in alphabetic order)

* `peppol-om-bom` - the Bill of Materials (BOM) with the managed versions of all peppol-om artifacts (since v1.2.5)
* `peppol-om-tdd` - contains the main logic to create OM TDD documents based on PINT OM documents as well as documentation
    * Main class to build a complete TDD from scratch is `PeppolOMTDD10Builder`
    * To run the Schematron validation, use class `PeppolOMTDDValidator`
* `peppol-om-tdd-datatypes` - contains the JAXB generated OM TDD data model
    * Main class to read and write TDD XML is `PeppolOMTDD10Marshaller`
* `peppol-om-testfiles` - contains Peppol OM specific test files as a reusable component
    * Main class is `PeppolOMTestFiles`

# Maven usage

Add the following to your `pom.xml` to use this artifact, replacing `x.y.z` with the real version number.

```xml
<dependency>
  <groupId>com.helger.peppol</groupId>
  <artifactId>peppol-om-tdd</artifactId>
  <version>x.y.z</version>
</dependency>
```

Alternatively use the following code in your `dependencyManagement` section to use it as a BOM:

```xml
<dependency>
  <groupId>com.helger.peppol</groupId>
  <artifactId>peppol-om-bom</artifactId>
  <version>x.y.z</version>
  <type>pom</type>
  <scope>import</scope>
</dependency>
```

Note: prior to v1.2.5 there was no dedicated BOM.

# Building

This project requires Apache Maven 3.x and Java 17 for building.
Simply run
```
mvn clean install
```
to build the solution.

# News and noteworthy

v1.2.6 - work in progress
* Requires at least ph-commons 12.9.2
* Added the new class `CPeppolOmVersion` in `peppol-om-tdd` with the constants `BUILD_VERSION` and `BUILD_TIMESTAMP`, read from the build-time generated `peppol-om-version.properties`

v1.2.5 - 2026-11-15
* Requires at least ph-commons 12.7.1
* Updated to ph-ubl 10.3.0 and ph-schematron 10.3.2
* Added the new module `peppol-om-bom` as a Maven BOM (Bill of Materials) for all peppol-om artifacts
* Added `sellerName` (IBT-027) and `buyerName` (IBT-044) to `PeppolOMTDD10ReportedTransactionBuilder`, emitted as `PartyLegalEntity/RegistrationName` and taken from Invoice/CreditNote in `initFromInvoice` and `initFromCreditNote`. See [PR #1](https://github.com/phax/peppol-om/pull/1) - thanks @vinit-thummar
* **Behaviour change:** seller name and buyer name are now mandatory in `PeppolOMTDD10ReportedTransactionBuilder` - `build ()` returns `null` if they are missing

v1.2.4 - 2026-10-22
* Requires ph-commons 12.5.2
* Added `logHandler (ILogHandler)` to `PeppolOMTDD10Builder` and all sub-builders.
  It receives the message of each missing or invalid required field (as error, warnings as warnings) when calling `build ()`; the default handler logs to the logger of the builder class.
  Use `ILogHandler.createForConsumer`, `ILogHandler.createForBiConsumer` or `ErrorListLogHandler` to redirect the messages, and `ILogHandler.createNoOp ()` to discard them. Call it first, because it is passed on to sub-builders created via lambda afterwards
* Added `isEveryRequiredFieldSet (ErrorList)` which collects the messages in an `ErrorList`, independent of the log handler
* Removed the public `isEveryRequiredFieldSet ()` and `isEveryRequiredFieldSet (boolean)` methods; use `isEveryRequiredFieldSet (ErrorList)` or `build ()` instead

v1.2.3 - 2026-10-02
* Added `PeppolOMInvoiceUUIDHelper` to calculate the Invoice UUID (BTOM-002) as UUID v5 according to the OM Solution Architecture v1.0.3, section 10.2.3
* Added the constant `CPeppolOMTDD.PEPPOL_OM_NAMESPACE` with the fixed UUID v5 namespace
* `PeppolOMTDD10ReportedTransactionBuilder.initFromInvoice` and `initFromCreditNote` now calculate the Invoice UUID if the source document has none

v1.2.2 - 2026-07-30
* Synchronized Schematron and example files with the updated OM TDD v1.0.1 release (2026-07-29) from https://docs.peppol.eu/poac/om/om-tdd/
* Schematron rule `ibr-tdd-42` now allows the Seller tax identifier to be omitted for import of goods, import of service RCM and profit margin self invoices

v1.2.1 - 2026-07-23
* Synchronized Schematron and example files with the updated OM TDD 2026-Q2-v1.0.1 release
* Schematron rule `ibr-tdd-27` now requires the ReportedDocument `cbc:UUID` (btom-07) to be a valid UUID version 5

v1.2.0 - 2026-07-22
* Synchronized XSD, Schematron and example files with the OM TDD 2026-Q2-v1.0.1 release (2026-07-17)
* Added the new mandatory Schematron rules `ibr-tdd-61`/`ibr-tdd-62` (Seller name) and `ibr-tdd-63`/`ibr-tdd-64` (Buyer name)
* Generated JAXB classes moved from package `com.helger.peppol.om.tdd.v100` to `com.helger.peppol.om.tdd.v10`

v1.1.0 - 2026-07-17
* Updated to ph-schematron v10.x

v1.0.0 - 2026-06-26
* Synchronized XSD, Schematron and example files with the final OM TDD v1.0.0 release (2026-06-23)

v0.9.0 - 2026-06-09
* Updated to the latest XSD + Schematron

v0.8.0 - 2026-04-28
* Initial version
* Namespace URI is `urn:peppol:schema:om-taxdata:1.0`
* Expected `CustomizationID` is `urn:peppol:taxdata:om-1`
* Expected `ProfileID` is `urn:peppol:taxreporting`

---

My personal [Coding Styleguide](https://github.com/phax/meta/blob/master/CodingStyleguide.md) |
It is appreciated if you star the GitHub project if you like it.
