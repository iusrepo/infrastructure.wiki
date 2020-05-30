### Package Source

IUS packages sources live in the [iusrepo organization][iusrepo].  These
repositories start with a clone of the equivalent Fedora package source.  This
is important to preserve the spec file history for debugging purposes.  For
more details, please see the [packaging walkthrough][walkthrough].

### CI Build

IUS uses [Cirrus CI][cirrus] to build our packages.  We utilize the free
[community cluster][cluster] with CentOS containers.  A big advantage of Cirrus
is that if at some point we need to build on actual RHEL, we can register a
cloud account as a [compute service][compute] and build on RHEL virtual
machines.

To enable Cirrus for git repositories in the [iusrepo organization][iusrepo],
all you need to do is add a `.cirrus.yml` configuration file to the root of the
repository.  Here is a basic example that will trigger a build on every commit
push (but not tag push).

```yaml
task:
  only_if: $CIRRUS_TAG == ''
  env:
    RELEASEVER: 7
  name: el$RELEASEVER
  container:
    image: centos:$RELEASEVER
  macros_script: |
    cat > $HOME/.rpmmacros << EOF
    %_sourcedir $PWD
    %_specdir $PWD
    %dist .el$RELEASEVER.ius
    %vendor IUS
    EOF
  epel_script:      yum --assumeyes install https://dl.fedoraproject.org/pub/epel/epel-release-latest-$(rpm -E %rhel).noarch.rpm
  toolchain_script: yum --assumeyes install yum-utils rpmdevtools @buildsys-build
  ius_script:       yum --assumeyes install https://repo.ius.io/ius-release-el$(rpm -E %rhel).rpm
  sources_script:   spectool --get-files $CIRRUS_REPO_NAME.spec
  srpm_script:      rpmbuild -bs $CIRRUS_REPO_NAME.spec
  builddep_script:  yum-builddep --assumeyes $HOME/rpmbuild/SRPMS/$CIRRUS_REPO_NAME-*.src.rpm
  rpm_script:       rpmbuild -bb $CIRRUS_REPO_NAME.spec
  gather_script:
    - mv --verbose $HOME/rpmbuild/SRPMS/*.src.rpm .
    - mv --verbose $HOME/rpmbuild/RPMS/*/*.rpm .
  results_artifacts:
    path: '*.rpm'
```

Some IUS packages still build for EL6 as well.  For those configure a
[matrix][matrix] to run two tasks with different values for `RELEASEVER`.

```diff
   env:
-    RELEASEVER: 7
+    matrix:
+      - RELEASEVER: 6
+      - RELEASEVER: 7
   name: el$RELEASEVER
```

The default [timeout][timeout] and [resource limits][limits] are sufficient for
most packages, but they can be adjusted if needed.

```diff
   name: el$RELEASEVER
+  timeout_in: 90m
   container:
     image: centos:$RELEASEVER
+    cpu: 4
+    memory: 8
   macros_script: |
```

Occasionally a build will need to enable epel-testing, ius-testing, or [CentOS
CR][cr].  This is also done in the Cirrus configuration.

```diff
   ius_script:       yum --assumeyes install https://repo.ius.io/ius-release-el$(rpm -E %rhel).rpm
+  repos_script:     yum-config-manager --enable epel-testing --enable ius-testing --enable cr
   sources_script:   spectool --get-files $CIRRUS_REPO_NAME.spec
```

With the Cirrus configuration in place, pushing commits to the git repository
triggers a build.  You can follow the build status in the [Cirrus
dashboard][dashboard].

[iusrepo]: https://github.com/iusrepo
[walkthrough]: https://github.com/iusrepo/packaging/wiki/Walkthrough
[cirrus]: https://cirrus-ci.org
[cluster]: https://cirrus-ci.org/guide/linux/#linux-containers
[compute]: https://cirrus-ci.org/guide/supported-computing-services/
[matrix]: https://cirrus-ci.org/guide/writing-tasks/#matrix-modification
[timeout]: https://cirrus-ci.org/faq/#instance-timed-out
[limits]: https://cirrus-ci.org/guide/linux/#linux-containers
[cr]: https://wiki.centos.org/AdditionalResources/Repositories/CR
[dashboard]: https://cirrus-ci.com/github/iusrepo