// Define the declarative pipeline structure
pipeline {
    // Specify the execution agent (runs on any available Jenkins node or agent)
    agent any

    // Define pipeline-level environment variables for reuse across stages
    environment {
        DIRECTORY_PATH         = 'src'                     // Path to the application source code directory
        TESTING_ENVIRONMENT    = 'SIT753_Testing'          // Identifier/name for the staging/testing environment
        PRODUCTION_ENVIRONMENT = 'Babs_Ajai_Production'    // Identifier/name for the live production environment
    }

    // Define the sequence of execution stages in the CI/CD workflow
    stages {

        // Stage 1: Build - Source retrieval and artifact generation
        stage('Build') {
            steps {
                // Log the source directory path retrieved from the environment variable
                echo "Fetching source code from: ${env.DIRECTORY_PATH}"
                
                // Simulate the build and packaging step (e.g., Maven, Gradle, npm, or Docker build)
                echo 'Compiling code and generating artefacts...'
            }
        }

        // Stage 2: Test - Automated verification
        stage('Test') {
            steps {
                // Execute unit tests to ensure isolated components function properly
                echo 'Running unit tests...'

                // Execute integration tests to ensure multi-component compatibility
                echo 'Running integration tests...'
            }
        }

        // Stage 3: Code Quality Check - Static code analysis and security auditing
        stage('Code Quality Check') {
            steps {
                // Run code quality analyzers (e.g., SonarQube, ESLint, or OWASP dependency check)
                echo 'Checking code quality...'
            }
        }

        // Stage 4: Deploy - Staging rollout
        stage('Deploy') {
            steps {
                // Deploy artifacts to the testing environment defined in the environment block
                echo "Deploying to: ${env.TESTING_ENVIRONMENT}"
            }
        }

        // Stage 5: Approval - Gating mechanism prior to production release
        stage('Approval') {
            steps {
                // Simulate an approval gate by introducing a 10-second delay
                echo 'Simulating manual approval - waiting for 10 seconds'
                sleep time: 10, unit: 'SECONDS'
            }
        }

        // Stage 6: Deploy to Production - Final live release
        stage('Deploy to Production') {
            steps {
                // Deploy the verified application release to the production server
                echo "Deploying to: ${env.PRODUCTION_ENVIRONMENT}"
            }
        }
    }

    // Post-execution handlers that run based on the overall build outcome
    post {

        // Executes on every build completion regardless of pass, fail, or abort
        always {
            // Log completion and run housekeeping tasks (e.g., stopping containers, workspace cleanup)
            echo 'Pipeline run completed. Running universal cleanup routines.'
        }

        // Executes only when every stage in the pipeline completes without error
        success {
            // Log success and trigger positive alerts (e.g., deployment notifications)
            echo 'Continuous delivery pipeline completed successfully.'
        }

        // Executes when the build finishes with warnings or non-fatal issues (e.g., failed test thresholds)
        unstable {
            // Log unstable status and flag review requirement for test/lint reports
            echo 'Pipeline marked as UNSTABLE. Review test reports.'
        }

        // Executes if any stage encounters an unhandled exception, syntax error, or command failure
        failure {
            // Log failure and trigger urgent alert channels (e.g., PagerDuty, Slack, Email)
            echo 'Pipeline FAILED. Check console logs for debugging.'
        }
    }
}
