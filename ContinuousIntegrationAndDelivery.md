### Jenkins 
Currently our [[pipeline | https://github.com/gigety/gigety/blob/master/Jenkinsfile]] is run from a local deployment of jenkins to avoid server cost. 
* ```brew services start jenkins-lts```
* Open [[ http://locahost:8081 | http://localhost:8081 ]] or [[http://samosamo | http://samosamo]] if /etc/hosts includes ```127.0.0.1 samosamo``` 
* login samo : samosamo
* Jenkins launch configuration can be configured at /usr/local/opt/jenkins-lts/homebrew.mxcl.jenkins-lts.plist