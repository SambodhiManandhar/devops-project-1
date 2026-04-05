# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|

  config.vm.define "db" do |db|
    db.vm.box      =  "bento/ubuntu-24.04"
    db.vm.hostname = "db"

    db.vm.network "private_network", ip: "192.168.56.20"

    db.vm.provider "virtualbox" do |vb|
      vb.name   = "db"
      vb.memory = "1024"
      vb.cpus   = 1
    end
  end

  config.vm.define "web" do |web|
    web.vm.box      =  "bento/ubuntu-24.04"
    web.vm.hostname = "web"

    web.vm.network "private_network", ip: "192.168.56.10"
    web.vm.network "forwarded_port",  guest: 80, host: 8080

    web.vm.provider "virtualbox" do |vb|
      vb.name   = "web"
      vb.memory = "1024"
      vb.cpus   = 1
    end
  end

end