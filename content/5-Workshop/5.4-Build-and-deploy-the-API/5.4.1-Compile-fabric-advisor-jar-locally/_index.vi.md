---
title: "Biên dịch fabric-advisor.jar tại máy local"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

Build fat jar tại máy local với JDK 21+ và Maven:

```bash
cd /path/to/fabric-intent-extractor-step-2
mvn -q clean package
ls -lh target/fabric-advisor.jar
node --check server.js
```

`maven-shade-plugin` đóng gói Jackson, json-schema-validator, SQLite JDBC và slf4j-nop vào `target/fabric-advisor.jar` và đặt main class là `vn.fabricadvisor.extractor.cli.FabricExtractorCli`.

Chạy demo offline để kiểm tra nhanh jar:

```bash
java -jar target/fabric-advisor.jar --search --demo --analyze 2>/dev/null
```

Chỉ cần build lại jar khi thay đổi mã Java hoặc `pom.xml`; thay đổi chỉ ở `server.js` không cần build lại jar.
