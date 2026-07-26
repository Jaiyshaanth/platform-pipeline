// =============================================================================
// PLATFORM PIPELINE — OPTIMISED (parallel fan-out).
//
// Identical work, but all five service pipelines are launched at once and the
// job finishes when the slowest one finishes. Combined with the caching and
// multi-stage changes inside each service pipeline, this is the Y.
//
// failFast: true — if one service breaks, stop burning CPU on the other four.
// =============================================================================
pipeline {
  agent any

  options {
    timestamps()
    timeout(time: 60, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '50'))
  }

  parameters {
    string(name: 'TARGET_BRANCH', defaultValue: 'develop',
           description: 'Which branch of each service to build')
    booleanParam(name: 'FAIL_FAST', defaultValue: true,
           description: 'Abort remaining services when one fails')
  }

  stages {
    stage('Build all services') {
      steps {
        script {
          def services = ['gateway-service', 'auth-service', 'catalog-service',
                          'order-service', 'notification-service']

          def branches = [:]
          services.each { name ->
            branches[name] = {
              build job: "${name}/${params.TARGET_BRANCH}", wait: true, propagate: true
            }
          }
          branches.failFast = params.FAIL_FAST

          parallel branches
        }
      }
    }

    stage('Platform smoke test') {
      steps {
        sh '''
          set -e
          FAILED=0
          for p in 31000 31001 31002 31003 31004; do
            printf "port %s ... " "$p"
            if curl -fsS --max-time 5 "http://172.17.0.1:$p/health" >/dev/null; then
              echo OK
            else
              echo FAIL; FAILED=1
            fi
          done
          exit $FAILED
        '''
      }
    }
  }

  post {
    always {
      echo "Platform build ${currentBuild.currentResult} in ${currentBuild.durationString}"
    }
  }
}
