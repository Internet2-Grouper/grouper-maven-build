node('docker') {
  def repo = 'https://github.com/Internet2/grouper.git'
  def jdk_id = 'Corretto-JDK8'
  // def java_home = '/home/centos/agent/tools/hudson.model.JDK/Corretto-JDK8/amazon-corretto-8.342.07.4-linux-x64'
 def java_home = sh(
   script: 'find /home/centos/agent/tools/hudson.model.JDK/Corretto-JDK8/ -maxdepth 1 -type d -name "ama*"', 
   returnStdout: true
  ).trim()
  sh "echo ${java_home}"
  def maven_id = 'maven'
  def gpg_cred_id = 'grouper-gpg-key'
  def sonatype_cred_id = 'grouper-sonatype-login'
  def gpg_key = '30C7F312'
  
  def git_tag = env.TAG_NAME ?: env.BRANCH_NAME
  git_tag='2.6.16'
  def tag_pattern = /^(\d+\.\d+\.\w+)$/
  def grouper_src_branch = "GROUPER_RELEASE_${git_tag}"
 
    if (git_tag ==~ tag_pattern ) {
        environment {
            JAVA_HOME=java_home
        }
        stage("PgpImport") {
            withCredentials([file(credentialsId: gpg_cred_id, variable: 'GPG_KEYS')]) {
                sh 'gpg --version'
                sh 'gpg --keyring=pubring.gpg --no-default-keyring --import $GPG_KEYS || true'
                sh 'echo $JAVA_HOME'
                sh 'java --version'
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
            sh 'echo JAVA_HOME=$JAVA_HOME'
            withMaven(
             def java_home = sh(
                     script: 'find /home/centos/agent/tools/hudson.model.JDK/Corretto-JDK8/ -maxdepth 1 -type d -name "ama*"', 
                     returnStdout: true
                ).trim()
                sh "echo ${java_home}"
                maven: maven_id,
                mavenSettingsFilePath: "travis/mvn.settings.xml",
                jdk: jdk_id
                ) {
                    sh "JAVA_HOME=${java_home} mvn -f grouper-parent versions:set -DnewVersion=${grouper_version}"
            }
        }

        stage('Build') {
            sh 'echo JAVA_HOME=$JAVA_HOME'
            withMaven(
                maven: maven_id,
                mavenSettingsFilePath: "travis/mvn.settings.xml",
                mavenOpts: '-Xmx2048m',
                jdk: jdk_id
                ) {
                   def java_home = sh(
                     script: 'find /home/centos/agent/tools/hudson.model.JDK/Corretto-JDK8/ -maxdepth 1 -type d -name "ama*"', 
                     returnStdout: true
                    ).trim()
                    sh "echo ${java_home}"
                    sh "JAVA_HOME=${java_home} mvn -f grouper-parent clean compile package"
            }
        }

        stage('Release') {
            withCredentials([usernamePassword(credentialsId: sonatype_cred_id, usernameVariable: 'SONATYPE_USER', passwordVariable: 'SONATYPE_PWD')]) {
                sh 'echo JAVA_HOME=$JAVA_HOME'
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
