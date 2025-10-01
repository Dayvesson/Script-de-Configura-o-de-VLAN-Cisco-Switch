# Script-de-Configura-o-de-VLAN-Cisco-Switch
! ================================================================
! UNIVERSAL VLAN CONFIG SCRIPT - CISCO SWITCH
! Autor: Seu Nome
! Objetivo: Criar e gerenciar VLANs de forma dinâmica e padronizada
! ================================================================

enable
configure terminal

! (Opcional) Definir hostname do switch
hostname SW-CORE-01

! ================================================================
! == CRIAÇÃO DE VLANs ==
! Altere ou adicione conforme necessidade
! ================================================================

! Exemplo de VLANs - adicione quantas quiser nesta seção:
vlan 10
 name VLAN_VOZ
vlan 20
 name VLAN_DADOS
vlan 30
 name VLAN_WIFI
vlan 40
 name VLAN_PRINTERS
vlan 50
 name VLAN_GUEST
vlan 99
 name VLAN_MGMT
exit

! ================================================================
! == INTERFACE DE GERENCIAMENTO ==
! Modifique o IP conforme seu plano de endereçamento
! ================================================================
interface vlan 99
 description MANAGEMENT_INTERFACE
 ip address 192.168.99.1 255.255.255.0
 no shutdown
exit

! ================================================================
! == CONFIGURAÇÃO DE PORTAS TRUNK ==
! Configure quais VLANs serão permitidas no trunk
! ================================================================
interface GigabitEthernet1/0/1
 description UPLINK_TO_CORE_OR_ROUTER
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan all
 spanning-tree portfast trunk
 no shutdown
exit

! ================================================================
! == PORTAS DE ACESSO ==
! Altere conforme necessidade de cada VLAN e dispositivo
! ================================================================

! Porta para VOZ
interface GigabitEthernet1/0/2
 description IP_PHONE
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 10
 spanning-tree portfast
 no shutdown
exit

! Porta para DADOS
interface GigabitEthernet1/0/3
 description USER_PC
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown
exit

! Porta para WIFI
interface GigabitEthernet1/0/4
 description WIFI_AP
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown
exit

! ================================================================
! == BOAS PRÁTICAS E SEGURANÇA (Opcional, recomendado) ==
! ================================================================

! Desativar portas não utilizadas
interface range GigabitEthernet1/0/10 - 1/0/48
 shutdown
exit

! Proteções básicas em trunks
spanning-tree portfast default
spanning-tree bpduguard default

! Salvar configuração
end
write memory
copy running-config startup-config
