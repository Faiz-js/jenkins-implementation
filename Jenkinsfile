pipeline {
	agent any

	environment {
		MESSAGE='I am loving Jenkins'
	}

	stages {
		stage('first') {
			steps {
				sh 'echo first'
			}
		}

		stage('second') {
			steps {
				sh 'echo second'
			}
		}

		stage('greetings') {
			steps {
				sh 'echo "hello everyone, $MESSAGE"'
			}
		}
	}
}
