node('docker') {
  def repo = 'https://github.com/Internet2/grouper.git'
  def jdk_id = 'Corretto-JDK17'
  // since Amazon Corretto is packaged in such a way that it is in a nested directory under the root of the tar file,
  // we have this script to find that directory, and use that for JAVA_HOME
  // the or true thing is to get around the fact this script will fail the first time a new jenkins worker node come up
  // e.g. /home/centos/agent/tools/hudson.model.JDK/Corretto-JDK17/amazon-corretto-17.0.16.8.1-linux-x64
  def java_home = sh(
   script: 'find /home/centos/agent/tools/hudson.model.JDK/Corretto-JDK17/ -maxdepth 1 -type d -name "ama*" || true', 
   returnStdout: true
  ).trim()
  sh "echo ${java_home}"
  def maven_id = 'maven'
  def gpg_cred_id = 'grouper-gpg-key'
  def sonatype_cred_id = 'grouper-sonatype-login'
  def gpg_key = '30C7F312'
  
  // hard coding the tag name for this testing of jdk17
  // def git_tag = env.TAG_NAME ?: env.BRANCH_NAME
  def git_tag = '5.19.0'
  def tag_pattern = /^(\d+\.\d+\.\w+)$/

  def grouper_src_branch = "GROUPER_RELEASE_${git_tag}"
 
    if (git_tag ==~ tag_pattern ) {
        environment {
          JAVA_HOME='/home/centos/agent/tools/hudson.model.JDK/Corretto-JDK17/amazon-corretto-17.0.15.6.1-linux-x64'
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
                    sh "JAVA_HOME=${java_home} mvn -f grouper-parent versions:set -DnewVersion=${grouper_version}"
            }
        }

        stage('Build') {
            withMaven(
                maven: maven_id,
                mavenSettingsFilePath: "travis/mvn.settings.xml",
                mavenOpts: '-Xmx2048m',
                jdk: jdk_id
                ) {
                    sh "JAVA_HOME=${java_home} mvn -f grouper-parent clean compile package"
            }
        }

        stage('Print env') {
            // No 'steps' block in Scripted Pipeline
            sh 'printenv'
        }
        stage('Release') {
            withCredentials([usernamePassword(credentialsId: grouper-sonatype-login, usernameVariable: 'SONATYPE_USER', passwordVariable: 'SONATYPE_PWD')]) {
                withMaven(
                    maven: maven_id,
                    mavenSettingsFilePath: "travis/mvn.settings.xml",
                    mavenOpts: '-Xmx2048m',
                    jdk: jdk_id
                    ) {
                        sh "JAVA_HOME=${java_home} mvn -f grouper-parent deploy -Prelease -Dgpg.keyname='${gpg_key}'"
                    }
            }
        }
    } else {
        currentBuild.result = 'ABORTED'
        error "Aborting build since tag doesn't match pattern '${tag_pattern}'"
    }
}
