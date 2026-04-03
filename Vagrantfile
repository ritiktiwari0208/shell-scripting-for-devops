Vagrant.configure("2") do |config|
  config.vm.box= "spox/ubuntu-arm"
  config.vm.network "private_network", ip:"192.168.56.22"
  config.vm.provider "virtualbox" do |vd|
    vd.memory="1024"
  end
end
