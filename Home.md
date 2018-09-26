# **1. Plataforma:**
Intel Core i7 -7500U CPU 2.90 GHZ
8GB RAM
Windows 10 Home single Languege - 64bit

# 2. Preparacao do Ambiente Mininet
## a.  Download and Install VirtualBox, a virtualization platform.
O Download do Virtual Box versão 5.2.18 para Windows pode ser realizado o no link: https://download.virtualbox.org/virtualbox/5.2.18/VirtualBox-5.2.18-124319-Win.exe
## b . Download the Mininet Ubuntu VM (64bit). 
	Feito o download da imagem da Maquina virtual do Mininet 2.2.2 para Ubuntu 14.04 LTS 64 bits  no link: https://github.com/mininet/mininet/releases/download/2.2.2/mininet-2.2.2-170321-ubuntu-14.04.4-server-amd64.zip\
## c.  Para realizar a primeira configuração do Mininet 
    •  Habilitar host-only network em preferencias no VirtualBox: 
         Arquivo -> Preferencias -> Rede -> Rede NAT -> NatNetwork
         Configuracoes -> Rede -> Adaptador 2
             Habilitar Placa de Rede
              Conectado a Placa de rede exclusiva de Hospedeiro (host-only)
              Nome: Virtualbox Host-only Ethernet  Adaptar
    • Importar arquivo da VM no VirtualBox
         File->Import Appliance e seleciona o arquivo .ovf
         Seguir os passo para criar a VM.
    • Habilitar host-only adapter : On your newly created VM, go to 
         Settings->Network->Adapter 2 and add a host-only-network adapter (using vboxnet0).
    • Start and login in your VM. When prompt login using mininet/mininet as user/password.
    • Check the available networks in your VM by typing “ifconfig”.
    • You should see both eth0 and eth1. One should have a 192.168.X.X (host-only) and the other 10.0.X.X (NATted). If one of the two is missing, run “sudo dhclient ethX” (replace with eth0 or eth1).
    • Check again with ifconfig. Write down the IP address for host-only - it should be something like 192.168.56.101. You’ll use this to SSH to your VM shortly.
    • Check Internet connectivity: Make sure you can access the Internet from your VM.
    • ping google.com
    • Download a necessary tool for Python plotting: 
    • sudo apt-get install python-matplotlib
    • Download pip, a Python package installation tool:
    • sudo apt-get install python-pip
    • Download termcolor, a Python package for color formatting in terminal:
    • pip install termcolor
    • SSH into your VM: Go back to your laptop. Open a terminal (Windows users try putty), and try to connect to your VM through ssh.
    • ssh mininet@192.168.X.X (replace with your host-only IP address)
    • Fonte:https://docs.google.com/document/d/15lUKK2PCL43EmRD4B0pJhiNSuusnWhiHpEgPRIGF918/pub

# 3. Instalacao do OpenDaylight Beryllium-SR2/re-9uild

* Fonte: https://nexus.opendaylight.org/content/groups/public/org/opendaylight/integration/distribution-karaf/0.4.2-Beryllium-SR2/distribution-karaf-0.4.2-Beryllium-SR2.tar.gz
* Passos:
Fonte https://github.com/ken1ma/opendaylight-playground/wiki/Beryllium-SR2
tar xzf distribution-karaf-0.4.2-Beryllium-SR2.tar.gz
cd distribution-karaf-0.4.2-Beryllium-SR2/
bin/karaf
Abrir uma nova janela do putty
apt-get install nmap

* video explicativo da instalacao - https://www.youtube.com/watch?v=K5E6_eik23k
http://www.brianlinkletter.com/using-the-opendaylight-sdn-controller-with-the-mininet-network-emulator/

* Open JDK - apt-get install openjdk-1-jdk
apt-get install maven






**# Steps to Reproduce**
**# References**