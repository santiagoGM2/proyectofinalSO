# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  
  # Deshabilitar verificación de Guest Additions
  config.vbguest.auto_update = false if Vagrant.has_plugin?("vagrant-vbguest")
  config.vm.synced_folder ".", "/vagrant", type: "virtualbox"
  
  # Aumentar timeout y configuración SSH
  config.vm.boot_timeout = 600
  config.ssh.insert_key = false
  
  # Configuración de la VM1 - Servidor Web (Nginx)
  config.vm.define "webserver" do |web|
    web.vm.box = "ubuntu/focal64"
    web.vm.hostname = "webserver"
    
    # Configuración de red
    web.vm.network "private_network", ip: "192.168.56.10"
    web.vm.network "forwarded_port", guest: 80, host: 8080
    web.vm.network "forwarded_port", guest: 9100, host: 9100
    
    # Recursos
    web.vm.provider "virtualbox" do |vb|
      vb.name = "DataExplorer-WebServer"
      vb.memory = "1024"
      vb.cpus = 2
      vb.gui = false
      vb.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
      vb.customize ["modifyvm", :id, "--natdnsproxy1", "on"]
    end
    
    # Provisionamiento con Ansible
    web.vm.provision "ansible_local" do |ansible|
      ansible.playbook = "/vagrant/ansible/playbook.yml"
      ansible.limit = "webserver"
      ansible.inventory_path = "/vagrant/ansible/inventory"
      ansible.install_mode = "default"
      ansible.verbose = true
    end
  end
  
  # Configuración de la VM2 - Monitoreo (Prometheus + Grafana)
  config.vm.define "monitoring" do |mon|
    mon.vm.box = "ubuntu/focal64"
    mon.vm.hostname = "monitoring"
    
    # Configuración de red
    mon.vm.network "private_network", ip: "192.168.56.11"
    mon.vm.network "forwarded_port", guest: 9090, host: 9090
    mon.vm.network "forwarded_port", guest: 3000, host: 3000
    
    # Recursos
    mon.vm.provider "virtualbox" do |vb|
      vb.name = "DataExplorer-Monitoring"
      vb.memory = "2048"
      vb.cpus = 2
      vb.gui = false
      vb.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
      vb.customize ["modifyvm", :id, "--natdnsproxy1", "on"]
    end
    
    # Provisionamiento con Ansible
    mon.vm.provision "ansible_local" do |ansible|
      ansible.playbook = "/vagrant/ansible/playbook.yml"
      ansible.limit = "monitoring"
      ansible.inventory_path = "/vagrant/ansible/inventory"
      ansible.install_mode = "default"
      ansible.verbose = true
    end
  end
  
end