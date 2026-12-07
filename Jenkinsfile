pipeline {
	agent any

	environment {
		MESSAGE='I am loving Jenkins'
	}

	parameters {
		string(name: 'USERNAME', defaultValue: 'test-user', description: 'These is the name of the user')	
		choice(name: 'ENV', choices: ['dev', 'stg', 'prd'], description: 'These are the environment')
		booleanParam(name: 'RUN_TEST', defaultValue: true, description: 'Specify if you want to run test or not')
	}

	stages {
		stage('first') {
			steps {
				sh 'echo first'
			}
		}

		stage('accessing parameter') {
			steps {
				echo "you username is ${params.USERNAME} and the environment is ${params.ENV}"
				echo "${params.RUN_TEST} run test"
			}
		}

		stage('greetings') {
			steps {
				sh 'echo "hello everyone, $MESSAGE"'
			}
		}
	}
}
