# ddd-scaffold-lite-v2 - DDD 脚手架

**提示**：本地构建时，可注释掉 `pom.xml` 中仅用于发包、但本机缺少的配置。

## 1. 本地构建

```shell
mvn clean install
```

- 在 IntelliJ IDEA 中执行该命令，会将脚手架安装到本地 Maven 仓库。

## 2. Maven Central 上传包

```shell
mvn clean install net.nicoulaj.maven.plugins:checksum-maven-plugin:1.10:artifacts
cd target
release_dir=central-bundle/io/github/quinlanxie/ddd-scaffold-lite-v2/2.4
mkdir -p "$release_dir"
pom=ddd-scaffold-lite-v2-2.4.pom
md5 -q "$pom" > "$pom.md5"
shasum -a 1 "$pom" | awk '{print $1}' > "$pom.sha1"
for artifact in ddd-scaffold-lite-v2-2.4.pom ddd-scaffold-lite-v2-2.4.jar ddd-scaffold-lite-v2-2.4-sources.jar ddd-scaffold-lite-v2-2.4-javadoc.jar; do
    cp "$artifact" "$artifact.asc" "$release_dir"
    if [ "$artifact" != "$pom" ]; then
        cp "$artifact.md5" "$artifact.sha1" "$release_dir"
    fi
done
cp "$pom.md5" "$pom.sha1" "$release_dir"
(cd central-bundle && zip -r ../bundle.zip io)
```

- 上传 Maven Central 时选择生成的 `target/bundle.zip`。其中的校验文件仅包含纯十六进制摘要。

## 3. 本地 Maven 仓库

```shell
/Users/xiekunlin/.m2/repository
```

- 将该 repository 路径配置为 IntelliJ IDEA 创建 Maven 工程时使用的本地仓库。

## 4. 私有仓库发布与 Archetype 生成

```shell
mvn deploy
```

```shell
mvn archetype:crawl
```

```shell
mvn deploy:deploy-file \
    -DgroupId=cn.quinlanxie \
    -DartifactId=scaffold-lite \
    -Dversion=2.4 \
    -Dpackaging=xml \
    -Dfile=/Users/xiekunlin/.m2/repository/archetype-catalog.xml \
    -Durl=https://xiekunlin-cn-hangzhou.devops.aliyuncs.com/packages/api/protocol/maven/frame-archetype \
    -DrepositoryId=2452122-release-dbuebF
```

```shell
mvn org.apache.maven.plugins:maven-archetype-plugin:3.2.0:generate \
    -DarchetypeGroupId=cn.quinlanxie \
    -DarchetypeArtifactId=scaffold-lite \
    -DarchetypeCatalog=https://xiekunlin-cn-hangzhou.devops.aliyuncs.com/packages/api/protocol/maven/frame-archetype \
    -DarchetypeVersion=2.4 \
    -DgroupId=cn.quinlanxie.testdemo \
    -DartifactId=testdemo \
    -Dversion=0.0.1-SNAPSHOT
```
