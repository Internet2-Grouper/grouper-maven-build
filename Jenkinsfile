def repo = 'git@github.com:Internet2/grouper.git'
def gpg_key = '1D3F3E9E30C7F312'
def jdk_id = 'Corretto-JDK8'
def maven_id = 'Maven-3.8.4'

def tag_pattern = /^GROUPER_RELEASE_(\d+\.\d+\.\w+)$/


node('docker') {
    if (params.branch_or_tag ==~ tag_pattern) {
        stage("Checkout") {
            checkout_result = checkout([
                            $class: 'GitSCM',
                            branches: [[name: params.branch_or_tag]],
                            extensions: [
                                [$class: 'LocalBranch'], [$class: 'WipeWorkspace'],
                                [$class: 'CloneOption', depth: 1, noTags: false, reference: '', shallow: true],
                            ],
                            //userRemoteConfigs: [[url: 'git@github.com:Internet2/grouper.git']]
                            userRemoteConfigs: [[url: 'repo']]
                        ]
                    )
            println checkout_result
        }

        stage('Build') {

            def grouper_version = (params.branch_or_tag =~ tag_pattern)[0][1]

            println "Extracted grouper version '${grouper_version}' from input '${params.branch_or_tag}'"

            withMaven(
                maven: maven_id,
                mavenSettingsFilePath: "travis/mvn.settings.xml",
                jdk: jdk_id
                ) {
                    //sh "mvn -f grouper-parent clean package"
                    sh "mvn -f grouper-parent versions:set -DnewVersion=${grouper_version}"
            }

            withMaven(
                maven: maven_id,
                mavenSettingsFilePath: "travis/mvn.settings.xml",
                mavenOpts: '-Xmx2048m',
                jdk: jdk_id
                ) {
                    sh "mvn -f grouper-misc/grouperClient clean compile"
            }
        }

        stage('Release') {
            withMaven(
                maven: maven_id,
                mavenSettingsFilePath: "travis/mvn.settings.xml",
                mavenOpts: '-Xmx2048m',
                jdk: jdk_id
                ) {
                sh "mvn -f grouper-misc/grouperClient package gpg:sign -Dgpg.keyname=${gpg_key}"
            }
        }
    } else {
        currentBuild.result = 'ABORTED'
        error "Aborting build since tag doesn't match pattern '${tag_pattern}'"
    }
}
