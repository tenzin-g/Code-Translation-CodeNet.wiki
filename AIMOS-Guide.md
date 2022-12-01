AIMOS is a IBM DCS supercomputer that any student or staff can get access to at RPI. 
To make an account: contact project leads (contact listed in ReadMe) or reach out to RCOS professor(s). 

Once an account is made: 
1) login into your account using the PIC + token you have created, password entry will follow 
2) once logged in, it will bring you to a landing pad
3) to gain access to some external sites (git), run these two commands to create a proxy
```sh
export http_proxy=http://proxy:8888
export https_proxy=$http_proxy
```
now try running the git command and make sure it is working.
full instructions here: https://docs.cci.rpi.edu/landingpads/Proxy/

4) to access the cluster front end nodes (needed for submitting jobs ex. GPU) run these commands
```sh 
ssh-keygen -t rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```
now you should have access to nodes by running this command
```sh
ssh dcsfen01
```
full instructions here: https://docs.cci.rpi.edu/landingpads/Passwordless_SSH/

5) for submitting jobs, there are numerous commands you can run depending on what you are looking for
here is a link to guide you through these commands: https://docs.cci.rpi.edu/Slurm/
