pipeline {
    agent {
        docker {
            image 'node:24-alpine'
            args '-u 0:0'
        }
    }

    stages {
        stage('Install') {
            steps {
                sh '''
                    apk add --no-cache libc6-compat openssl
                    npm install -g pnpm@10.11.0
                    pnpm install --frozen-lockfile
                '''
            }
        }

        stage('Lint') {
            steps {
                sh 'pnpm exec eslint "{src,apps,libs,test}/**/*.ts"'
            }
        }

        stage('Build') {
            steps {
                sh 'pnpm run build'
            }
        }

        stage('Test') {
            steps {
                sh 'pnpm test'
            }
        }
    }
}
