# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  
  # Общие настройки для всех VM
  config.vm.box = "ubuntu/focal64"  # Ubuntu 20.04 LTS
  config.vm.provider "virtualbox" do |vb|
    vb.memory = "1024"
    vb.cpus = 1
  end

  # Первая виртуальная машина (оригинал)
  config.vm.define "ubuntu-original" do |original|
    original.vm.hostname = "ubuntu-original"
    original.vm.network "private_network", ip: "192.168.56.10"
    
    original.vm.provider "virtualbox" do |vb|
      vb.name = "ubuntu-original"
    end

    # Дополнительная настройка для первой VM
    original.vm.provision "shell", inline: <<-SHELL
      apt-get update
      apt-get install -y net-tools curl
      echo "=== Оригинальная VM создана ==="
      echo "IP адрес: 192.168.56.10"
      hostname -I
    SHELL
  end

  # Вторая виртуальная машина (клон)
  config.vm.define "ubuntu-clone" do |clone|
    clone.vm.hostname = "ubuntu-clone"
    clone.vm.network "private_network", ip: "192.168.56.11"
    
    clone.vm.provider "virtualbox" do |vb|
      vb.name = "ubuntu-clone"
    end

    # Дополнительная настройка для второй VM
    clone.vm.provision "shell", inline: <<-SHELL
      apt-get update
      apt-get install -y net-tools curl
      echo "=== Клон VM создан ==="
      echo "IP адрес: 192.168.56.11"
      hostname -I
    SHELL
  end

end