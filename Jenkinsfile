pipeline {
	agent any

	environment {
		MESSAGE='I am loving Jenkins'
		TEST_CRED=credentials('test_credentials')
	}

	parameters {
		string(name: 'USERNAME', defaultValue: 'test-user', description: 'These is the name of the user')	
		choice(name: 'ENV', choices: ['dev', 'stg', 'prd'], description: 'These are the environment')
		booleanParam(name: 'COVID', defaultValue: true, description: 'Are you covid positive or negative')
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
				echo "You are covid ${params.COVID}"
			}
		}

		stage('greetings') {
			steps {
				sh 'echo "hello everyone, $MESSAGE"'
			}
		}

		stage('credentials stage') {
			steps {
				echo "username is ${env.TEST_CRED_USR} and password is ${env.TEST_CRED_PSW}"
			}
		}
	}
}
