# Vagrantfile - Infrastructure Base Stack Lab
# Two Ubuntu nodes, host as Ansible controller

Vagrant.configure("2") do |config|
  
  # Use the same base box for both nodes
  config.vm.box = "ubuntu/jammy64"  # Ubuntu 22.04
  
  # Disable default synced folder (optional, keeps things clean)
  config.vm.synced_folder ".", "/vagrant", disabled: true
  
  # Hostmanager plugin for automatic /etc/hosts updates
  config.hostmanager.enabled = true
  config.hostmanager.manage_host = true
  config.hostmanager.manage_guest = true

  # === NODE 1: First target ===
  config.vm.define "node1" do |node1|
    node1.vm.hostname = "node1"
    node1.vm.network "private_network", ip: "192.168.56.11"
    
    node1.vm.provider "virtualbox" do |vb|
      vb.memory = "512"
      vb.cpus = 1
      vb.name = "ansible-lab-node1"
    end
  end
  
  # prevent vagrant from replacing keys
  config.ssh.insert_key = false

  # === NODE 2: Second target ===
  config.vm.define "node2" do |node2|
    node2.vm.hostname = "node2"
    node2.vm.network "private_network", ip: "192.168.56.12"
    
    node2.vm.provider "virtualbox" do |vb|
      vb.memory = "512"
      vb.cpus = 1
      vb.name = "ansible-lab-node2"
    end
  end

end
