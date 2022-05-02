✅ Para uma instalação mínima do servidor HTTP, emita o comando a seguir.

yum install httpd
✅ Se desejar uma instalação mais completa, você pode instalar o grupo de pacotes Servidor Web.

yum groupinstall "Web Server"
✅ Certifique-se de que o arquivo /etc/hosts contenha referências para o endereço de loopback e o nome do host.

127.0.0.1      localhost localhost.localdomain localhost4 localhost4.localdomain4
192.168.122.89 rhce1.localdomain rhce1
✅ Ligue o servidor HTTP e certifique-se de que ele seja iniciado automaticamente na reinicialização.

service httpd start
chkconfig httpd on
✅ O servidor HTTP agora está instalado e em execução.
✅ Os arquivos de configuração HTTP estão localizados no diretório /etc/httpd, com o arquivo de configuração principal sendo o arquivo /etc/httpd/conf/httpd.conf. A raiz do documento padrão é /var/www/html.

✅ Quaisquer arquivos ou diretórios abaixo desse ponto ficarão visíveis usando um navegador assim que você configurar o firewall.
✅ As alterações no arquivo /etc/httpd/conf/httpd.conf devem ser seguidas por um recarregamento ou reinicialização do serviço httpd.

service httpd reload
# OR
service httpd restart