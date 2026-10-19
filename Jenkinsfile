node('docker') {
  def repo = 'https://github.com/Internet2/grouper.git'
  def jdk_id = 'Corretto-JDK17'
  // since Amazon Corretto is packaged in such a way that it is in a nested directory under the root of the tar file,
  // JAVA_HOME has to point at that nested directory
  // e.g. /home/centos/agent/tools/hudson.model.JDK/Corretto-JDK17/amazon-corretto-v.w.x.y.z-linux-x64
  // The JDK tool installs from the corretto "latest" URL, so withMaven(jdk: ...) re-unpacks it whenever a new
  // corretto is released, replacing the old nested directory.  So do NOT resolve the directory up front (it can be
  // deleted before maven runs); this is a shell substitution evaluated inside each sh step, after the tool is installed.
  // Single quotes so groovy does not interpolate the $( )
  def java_home = '$(find /home/centos/agent/tools/hudson.model.JDK/Corretto-JDK17/ -maxdepth 1 -type d -name "amazon-corretto-*" | sort -V | tail -1)'
  def maven_id = 'maven'
  def gpg_cred_id = 'grouper-gpg-key'
  def sonatype_cred_id = 'grouper-sonatype-login'
  def gpg_key = '30C7F312'
  
  // hard coding the tag name for this testing of jdk17
  // def git_tag = env.TAG_NAME ?: env.BRANCH_NAME
  def git_tag = '7.9.0'
  def tag_pattern = /^(\d+\.\d+\.\w+)$/

  def grouper_src_branch = "GROUPER_RELEASE_${git_tag}"
 
    if (git_tag ==~ tag_pattern ) {
        environment {
          // this is the jenkins java version
          JAVA_HOME='/home/centos/agent/tools/hudson.model.JDK/Corretto-JDK17/amazon-corretto-17.0.20.12.1-linux-x64'
        }
        stage("PgpImport") {
            withCredentials([file(credentialsId: gpg_cred_id, variable: 'GPG_KEYS')]) {
                sh 'gpg --version'
                sh 'gpg --keyring=pubring.gpg --no-default-keyring --import $GPG_KEYS || true'
            }
        }
        stage("Checkout") {
            checkout_result = checkout([
                            $class: 'GitSCM',
                            branches: [[name: grouper_src_branch]],
                            extensions: [
                                [$class: 'LocalBranch'],
                                [$class: 'WipeWorkspace'],
                                [$class: 'CloneOption', noTags: false, shallow: true],
                            ],
                            userRemoteConfigs: [[url: repo]]
                        ]
                    )
        }

        stage('Version') {
            def grouper_version = (git_tag =~ tag_pattern)[0][1]
            println "Extracted grouper version '${grouper_version}' from input '${git_tag}'"
            withMaven(
                maven: maven_id,
                mavenSettingsFilePath: "travis/mvn.settings.xml",
                jdk: jdk_id
                ) {
                    sh "export JAVA_HOME=${java_home} && echo JAVA_HOME=\$JAVA_HOME && mvn -f grouper-parent versions:set -DnewVersion=${grouper_version}"
            }
        }

        stage('Build') {
            withMaven(
                maven: maven_id,
                mavenSettingsFilePath: "travis/mvn.settings.xml",
                mavenOpts: '-Xmx2048m',
                jdk: jdk_id
                ) {
                    sh "export JAVA_HOME=${java_home} && echo JAVA_HOME=\$JAVA_HOME && mvn -f grouper-parent clean compile package"
            }
        }

        stage('Release') {
            withCredentials([usernamePassword(credentialsId: sonatype_cred_id, usernameVariable: 'SONATYPE_USER', passwordVariable: 'SONATYPE_PWD')]) {
                withMaven(
                    maven: maven_id,
                    mavenSettingsFilePath: "travis/mvn.settings.xml",
                    mavenOpts: '-Xmx2048m',
                    jdk: jdk_id
                    ) {
                        // -Dmaven.test.skip=true: do not build/publish the -tests.jar artifacts (Maven Central release size limit).
                        // Needs a GROUPER_RELEASE tag that includes GRP-7455 (test-jar deps in a profile), else the build fails
                        sh "export JAVA_HOME=${java_home} && echo JAVA_HOME=\$JAVA_HOME && mvn -f grouper-parent deploy -Prelease -Dmaven.test.skip=true -Dgpg.keyname='${gpg_key}'"
                    }
            }
        }
    } else {
        currentBuild.result = 'ABORTED'
        error "Aborting build since tag doesn't match pattern '${tag_pattern}'"
    }
}
