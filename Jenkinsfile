pipeline {
	agent any

	environment {
		MESSAGE='I am loving Jenkins'
	}

	parameters {
		string(name: 'USERNAME', defaultValue: 'test-user', description: 'These is the name of the user')	
	}

	stages {
		stage('first') {
			steps {
				sh 'echo first'
			}
		}

		stage('accessing parameter') {
			steps {
				echo "you username is ${params.USERNAME}"
			}
		}

		stage('greetings') {
			steps {
				sh 'echo "hello everyone, $MESSAGE"'
			}
		}
	}
}
