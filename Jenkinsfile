pipeline {
    agent { label 'agent-1' }

    environment {
        RPM_VERSION = '2.0'
        DEB_VERSION = '1.2'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'ls -la'
            }
        }

        stage('Test Script') {
            steps {
                sh 'bash -n count_files.sh'
                sh 'bash count_files.sh /tmp txt'
            }
        }

        stage('Shellcheck Analysis') {
            steps {
                sh 'shellcheck -e SC1091 count_files.sh'
            }
        }

        stage('Build Packages') {
            parallel {
                stage('Build RPM') {
                    agent {
                        docker {
                            image 'fedora:45'
                            args '-u root'
                            reuseNode true
                        }
                    }

                    steps {
                        sh '''
                            dnf install -y rpm-build rpmdevtools tar gzip
                            export HOME=/root
                            rpmdev-setuptree

                            mkdir -p ~/rpmbuild/SOURCES/count-files-${RPM_VERSION}
                            cp count_files.sh rpm/count_files.1 rpm/count-files.conf ~/rpmbuild/SOURCES/count-files-${RPM_VERSION}/

                            cd ~/rpmbuild/SOURCES
                            tar czvf count-files-${RPM_VERSION}.tar.gz count-files-${RPM_VERSION}

                            cp "$WORKSPACE/rpm/count-files.spec" ~/rpmbuild/SPECS/
                            rpmbuild -ba ~/rpmbuild/SPECS/count-files.spec
                            cp ~/rpmbuild/RPMS/noarch/*.rpm "$WORKSPACE/"
                        '''
                    }
                }

                stage('Build DEB') {
                    agent {
                        docker {
                            image 'ubuntu:24.04'
                            args '-u root'
                            reuseNode true
                        }
                    }

                    steps {
                        sh '''
                            apt-get update
                            apt-get install -y build-essential debhelper devscripts

                            mkdir -p build/count-files-${DEB_VERSION}
                            cp count_files.sh build/count-files-${DEB_VERSION}/
                            cp -r debian build/count-files-${DEB_VERSION}/

                            chmod +x build/count-files-${DEB_VERSION}/debian/rules
                            chmod +x build/count-files-${DEB_VERSION}/debian/postinst
                            chmod +x build/count-files-${DEB_VERSION}/debian/prerm

                            cd build/count-files-${DEB_VERSION}
                            dpkg-buildpackage -us -uc -b

                            cp ../*.deb "$WORKSPACE/"
                            chown -R 1000:1000 "$WORKSPACE/build"
                        '''
                    }
                }
            }
        }

        stage('Test RPM Installation') {
            agent {
                docker {
                    image 'fedora:45'
                    args '-u root'
                    reuseNode true
                }
            }

            steps {
                sh '''
                    dnf install -y ./count-files-*.rpm
                    count_files /tmp txt
                    dnf remove -y count-files
                '''
            }
        }

        stage('Test DEB Installation') {
            agent {
                docker {
                    image 'ubuntu:24.04'
                    args '-u root'
                    reuseNode true
                }
            }

            steps {
                sh '''
                    apt-get update
                    apt-get install -y ./count-files_*.deb
                    count_files /tmp txt
                    apt-get remove -y count-files
                '''
            }
        }

        stage('Publish Packages') {
            steps {
                withCredentials([string(credentialsId: 'github-release-token', variable: 'GH_TOKEN')]) {
                    sh '''
                        RELEASE_TAG="lab8-rpm${RPM_VERSION}-deb${DEB_VERSION}"

                        gh release view "$RELEASE_TAG" --repo hrebinnik-maks/spaos ||
                        gh release create "$RELEASE_TAG" \
                            --repo hrebinnik-maks/spaos \
                            --target main \
                            --title "RPM ${RPM_VERSION} / DEB ${DEB_VERSION}" \
                            --notes "Packages built by Jenkins"

                        gh release upload "$RELEASE_TAG" \
                            *.rpm *.deb \
                            --repo hrebinnik-maks/spaos \
                            --clobber
                    '''
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished.'
        }

        success {
            archiveArtifacts artifacts: '*.rpm,*.deb'
            echo 'Build completed successfully!'
        }

        failure {
            echo 'Build failed!'

            mail to: 'grebinnikmaksim8@gmail.com',
                 subject: "Jenkins: ${env.JOB_NAME} - FAILURE",
                 body: "Build #${env.BUILD_NUMBER} failed.\n${env.BUILD_URL}"
        }

        cleanup {
            echo 'Cleaning workspace...'
            deleteDir()
        }
    }
}
