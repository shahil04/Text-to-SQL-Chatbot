pipeline {
    agent any

    environment {
        PATH = "/var/lib/jenkins/.local/bin:/root/.local/bin:/usr/local/bin:${PATH}"
    }

    stages {
        stage('Checkout') {
            steps {
                sh '''
                    set -eu
                    git --version
                '''
                git branch: 'master', url: 'https://github.com/shahil04/Text-to-SQL-Chatbot.git'
            }
        }

        stage('Install dependencies with uv') {
            steps {
                sh '''
                    set -eu
                    export PATH="/var/lib/jenkins/.local/bin:/root/.local/bin:/usr/local/bin:$PATH"
                    if ! command -v uv >/dev/null 2>&1; then
                        curl -LsSf https://astral.sh/uv/install.sh | sh
                    fi
                    uv --version
                    uv venv --python 3.12 .venv
                    uv pip install --python .venv/bin/python -r requirements.txt
                '''
            }
        }

        stage('Check demo_sqllite.py syntax') {
            steps {
                sh '''
                    set -eu
                    uv run --python 3.12 python -m py_compile demo_sqllite.py
                '''
            }
        }

        stage('Validate SQLite database') {
            steps {
                sh '''
                    set -eu
                    uv run --pythons 3.12 python -c "import sqlite3; connection = sqlite3.connect('uber.db'); result = connection.execute('PRAGMA integrity_check').fetchone()[0]; connection.close(); print('Database:', result); raise SystemExit(result != 'ok')"
                '''
            }
        }

        stage('Run Streamlit app (demo_sqllite.py)') {
            steps {
                sh '''
                    set -eu
                    uv run --python 3.12 streamlit run demo_sqllite.py --server.headless true --server.address 0.0.0.0 --server.port 8501
                '''
            }
        }
    }
}
