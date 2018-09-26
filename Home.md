# **1. Plataforma:**
* Intel Core i7 -7500U CPU 2.90 GHZ - 8GB RAM - Windows 10 Home single Languege - 64bit

# 2. Preparacao do Ambiente Mininet
## a.  Download and Install VirtualBox, a virtualization platform.
* O Download do Virtual Box versão 5.2.18 para Windows pode ser realizado o no link: https://download.virtualbox.org/virtualbox/5.2.18/VirtualBox-5.2.18-124319-Win.exe
## b . Download the Mininet Ubuntu VM (64bit). 
* Feito o download da imagem da Maquina virtual do Mininet 2.2.2 para Ubuntu 14.04 LTS 64 bits  no link: https://github.com/mininet/mininet/releases/download/2.2.2/mininet-2.2.2-170321-ubuntu-14.04.4-server-amd64.zip\
## c.  Para realizar a primeira configuração do Mininet 
* Importar arquivo da VM no VirtualBox
1. File->Import Appliance e seleciona o arquivo .ovf
* Habilitar host-only network em preferencias no VirtualBox: 
1. Configuracoes -> Rede -> Adaptador 2
2. Habilitar Placa de Rede
3. Conectado a Placa de rede exclusiva de Hospedeiro (host-only)
4. Nome: Virtualbox Host-only Ethernet  Adaptar
5. Iniciar a VM e realizar o login usurio:mininet senha:mininet.
6. Verificar as redes disponiveis na VM  executando o comando “ifconfig”.
7. Existiram eth0: 192.168.56.101 (host-only), eth1: 10.0.2.15 (NATted). 
8. If one of the two is missing, run “sudo dhclient ethX” (replace with eth0 or eth1).
9. Check again with ifconfig. Write down the IP address for host-only - it should be something like 192.168.56.101. You’ll use this to SSH to your VM shortly.
* Verificar se o acesso com internet esta ok, executando o comando `ping google.com`
* realizar a atualizacao do Ubuntu 
1. sudo su
2.       apt-get update
3.       apt-get upgrade
* Download a necessary tool for Python plotting: 
1. apt-get install python-matplotlib
2. apt-get install python-pip
* Download termcolor, a Python package for color formatting in terminal:
1. pip install termcolor
* SSH into your VM: Go back to your laptop. Open a terminal (Windows users try putty), and try to connect to your VM through ssh.
1. ssh mininet@192.168.X.X (replace with your host-only IP address)
* Fonte:https://docs.google.com/document/d/15lUKK2PCL43EmRD4B0pJhiNSuusnWhiHpEgPRIGF918/pub
# 3. Instalacao do JDK
apt-get install openjdk-1-jdk maven default-jre-headless nmap bwm-ng
Set the JAVA_HOME environment variable. Edit the bashrc file
nano ~/.bashrc
Add the following line to the bashrc file:
export JAVA_HOME=/usr/lib/jvm/default-java
Then run the file:a
brian@odl:~$ source ~/.bashrc

# 4. Instalacao do OpenDaylight Beryllium-SR2/re-9uild

* Fonte: https://nexus.opendaylight.org/content/groups/public/org/opendaylight/integration/distribution-karaf/0.4.2-Beryllium-SR2/distribution-karaf-0.4.2-Beryllium-SR2.tar.gz
* Passos:
Fonte https://github.com/ken1ma/opendaylight-playground/wiki/Beryllium-SR2
tar xzf distribution-karaf-0.4.2-Beryllium-SR2.tar.gz
cd distribution-karaf-0.4.2-Beryllium-SR2/
bin/karaf
feature:install odl-restconf odl-l2switch-switch odl-mdsal-apidocs odl-dlux-all


* video explicativo da instalacao - https://www.youtube.com/watch?v=K5E6_eik23k
http://www.brianlinkletter.com/using-the-opendaylight-sdn-controller-with-the-mininet-network-emulator/





**# Steps to Reproduce**
1. Run “git clone https://github.com/ctuong/CS244.git ”
2. Run “cd CS244”
3. Run “sudo sh install.sh”
4. Run “sudo sh run.sh”


**# References**