OpenStack을 CentOS에 설치하는 과정을 정리해 봅니다.  

- 처음부터 설치하는 방법이 표준이지만, 우선 편하게 테스트하기 위해서 PackStack을 이용해서 설치해 봤습니다. 

#1. Cent-OS 7 설치

    Cent-OS7을 minimal edition으로 설치한다. 
      (설치 시, 루트디렉토리("/")를 최대한 크게 잡아준다. OpenStack의 주작업 디렉토리는 "/" 이다.)

#2. pre-configure

    1. 플랫폼 가상화 관리를 위한 오픈소스 API, 데몬 및 관리도구인 libvirtd를 중지한다. 
       # systemctl stop libvirtd
       # systemctl status libvirtd 

    2. 방화벽 서비스를 중지한다. (보안상으론 권장하지 않지만, 일단 서비스가 되는 것을 확인하고 룰을 설정하는 편이 편리하다) 
       # systemctl disable firewalld
       # systemctl stop firewalld 

    3. NetworkManager를 중지한다. 
       # systemctl disable NetworkManager
       # systemctl stop NetworkManager 

    4. Network를 활성화 한다. 
       # systemctl enable network
       # systemctl start network

    5. OpenStack을 받기위한 Repository 설정
       # yum install -y https://rdoproject.org/repos/rdo-release.rpm
       # yum update -y

#3. OpenStack-PackStack 설치하기 

       # yum install -y openstack-packstack

#4. OpenStack 설치하기 

       # packstack --allinone --provision-demo=n --os-neutron-ovs-bridge-mappings=extnet:br-ex --os-neutron-ovs-bridge-interfaces=br-ex:enp3s0 --os-neutron-ml2-type-drivers=vxlan,flat
