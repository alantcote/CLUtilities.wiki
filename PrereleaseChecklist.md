# Prerelease Checklist (work in progress)

* Plan and perform the checklist (and release, itself) deliberately, assuming nothing.
* No build errors.
* No unjustified build warnings.
* Tidy and readable pom.xml.
* Audit the Javadoc comments.
    * No errors or warnings when generating API documentation.
    * The generated documentation is accurate, clear, and usable.
    * Each delivery-intent package includes an appropriate package-info.java.
    * Where practical, any links to external API documentation should be live and functional and should reference the correct release version.
* Every delivery-intent class has a peer test case that tests every method.
    * There may be test methods that are left to pass without actually testing anything, if no practical or useful way of testing can be found.
* The package structure is rational.
* The module-info.java is correct and declares only a minimum set of dependencies.
* Make sure all the community health documents will be included in the release. A statement of the license is key.
* Update the pom.xml.
    * The pom.xml should declare the correct verion.
    * The minimum set of dependencies is declared, with appropriate scoping.
    * The newest non-snapshot version of each dependency is used, with any exceptions to this rule documented with suitable reasons.
* Delivery-intent code is well formatted and causes no compiler errors or unjustified warnings.
* If there was a previous release, then the release notes should include prose summarizing the changes between the releases.
    * If more detail should be provided, the release notes should direct the reader to documents and/or web pages that provide it.