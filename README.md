# MuleSoft Parent POM Example

This repository contains a practical example of a MuleSoft parent POM. The parent POM centralizes shared Maven properties, dependency versions, Mule Maven Plugin configuration, repositories, CloudHub 2.0 deployment settings, and publication configuration for several Mule applications.

The POM uses Maven inheritance to reduce duplication in the application POMs. The parent POM manages common runtime, connector, plugin, and deployment values, while each child application keeps its own artifact coordinates and application-specific dependencies or overrides.

The `sample-app-a` and `sample-app-b` directories contain copies of two sample child POMs. They demonstrate dependency inheritance, child-specific CloudHub 2.0 properties, shared libraries, and the use of `combine.children="append"` to add properties or secure properties without replacing the parent configuration.

This is an example rather than a production-ready corporate template. It includes fixed example coordinates and deployment values, so they should be replaced before reusing the structure in an organization. Secrets and credentials must not be committed to the repository.

