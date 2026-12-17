pipeline {
    agent any

    environment {
        IMAGE = "sample-app:${env.BUILD_NUMBER}"
    }

    stages {
        stage('Build') {
            steps {
                sh 'docker build -t $IMAGE .'
            }
        }

        stage('Deploy to Staging') {
            steps {
                script { deploy('staging', '8085', startedBy()) }
            }
        }

        stage('Deploy to Production') {
            steps {
                script {
                    def approver = input(message: 'Deploy to Production?', ok: 'Deploy', submitterParameter: 'APPROVER')
                    deploy('production', '8086', approver)
                }
            }
        }
    }
}

def startedBy() {
    def causes = currentBuild.getBuildCauses('hudson.model.Cause$UserIdCause')
    return causes ? causes[0].userId : 'auto'
}

def deploy(String target, String port, String user) {
    def status = 'SUCCESS'
    try {
        sh "docker rm -f app-${target} || true"
        sh "docker run -d --name app-${target} --restart unless-stopped -p ${port}:80 ${env.IMAGE}"
    } catch (err) {
        status = 'FAILED'
        throw err
    } finally {
        def time = sh(script: 'date "+%d-%m-%Y %H:%M:%S"', returnStdout: true).trim()
        sh "echo '${env.BUILD_NUMBER},${target},${user},${time},${status}' >> \$JENKINS_HOME/deploy-history.csv"

        def previous = currentBuild.description ? currentBuild.description + ' | ' : ''
        currentBuild.description = previous + "${target}: ${status} by ${user} at ${time}"

        updateDashboard()
    }
}

def updateDashboard() {
    writeFile file: 'dashboard.sh', text: '''#!/bin/sh
set -e
CSV="$JENKINS_HOME/deploy-history.csv"

rows() {
    awk -F, '{s = ($5 == "" ? "SUCCESS" : $5); printf "<tr><td>%s</td><td>#%s</td><td>%s</td><td>%s</td><td class=%s>%s</td></tr>\\n", $2, $1, $3, $4, s, s}'
}

summary() {
    awk -F, '
    { if ($5 == "FAILED") { bad[$2]++; lastbad[$2] = $4 } else { ok[$2]++; lastok[$2] = $4 } }
    END {
        split("staging production", e, " ")
        for (i = 1; i <= 2; i++) {
            n = e[i]
            printf "<tr><td>%s</td><td class=SUCCESS>%d</td><td class=FAILED>%d</td><td>%d</td><td>%s</td><td>%s</td></tr>\\n", n, ok[n], bad[n], ok[n] + bad[n], (lastok[n] ? lastok[n] : "-"), (lastbad[n] ? lastbad[n] : "-")
        }
    }' "$CSV"
}

HEAD='<tr><th>Environment</th><th>Build</th><th>Deployed By</th><th>Date and Time (IST)</th><th>Status</th></tr>'

{
    echo '<!DOCTYPE html><meta charset="utf-8"><meta http-equiv="refresh" content="10"><title>Deployment Dashboard</title>'
    echo '<style>body{font-family:sans-serif;margin:32px}table{border-collapse:collapse;margin-bottom:32px}th,td{border:1px solid #ccc;padding:8px 16px;text-align:left}.SUCCESS{color:green;font-weight:bold}.FAILED{color:red;font-weight:bold}</style>'
    echo '<h1>Deployment Dashboard</h1><h2>Summary</h2><table><tr><th>Environment</th><th>Success</th><th>Failed</th><th>Total</th><th>Last Success</th><th>Last Failure</th></tr>'
    summary
    echo "</table><h2>Latest Deployment</h2><table>$HEAD"
    for env in staging production; do
        grep ",$env," "$CSV" | tail -n 1 | rows
    done
    echo "</table><h2>Deployment History</h2><table>$HEAD"
    tac "$CSV" | rows
    echo '</table>'
} > dashboard.html

docker inspect deploy-dashboard >/dev/null 2>&1 || docker run -d --name deploy-dashboard --restart unless-stopped -p 8087:80 nginx:alpine
docker cp dashboard.html deploy-dashboard:/usr/share/nginx/html/index.html
'''
    sh 'sh dashboard.sh'
}
