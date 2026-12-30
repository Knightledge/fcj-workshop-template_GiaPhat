---
title: "Compile fabric-advisor.jar locally"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

Build the fat jar locally with JDK 21+ and Maven:

```bash
cd /path/to/fabric-intent-extractor-step-2
mvn -q clean package
ls -lh target/fabric-advisor.jar
node --check server.js
```

`maven-shade-plugin` bundles Jackson, json-schema-validator, SQLite JDBC and slf4j-nop into `target/fabric-advisor.jar` and sets the main class to `vn.fabricadvisor.extractor.cli.FabricExtractorCli`.

Run the offline demo to sanity-check the jar:

```bash
java -jar target/fabric-advisor.jar --search --demo --analyze 2>/dev/null
```

Only rebuild the jar when Java code or `pom.xml` changes; Node-only changes to `server.js` do not require a jar rebuild.
