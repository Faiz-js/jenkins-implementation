pipeline {
	agent any;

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

		stage('third') {
			steps {
				sh '''
					echo third
					echo fourth
				'''
			}
		}
	}
}
