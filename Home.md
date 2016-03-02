<h1>Procedimento de Instalação do Template Fluig para Monitoramento do Pool de Banco de Dados (zfluigmonitorjms) para zabbix.<h1>

<h2>Requisitos</h2>
<ul>
<li>Sistema operacional: <b>Linux</b></li>
<li>Versão Zabbix: <b>2.0 ou superior</b></li>
<li>Comandos necessários para o script: <b>jboss-cli.sh</b></li>
</ul>
<hr>
<h2>Configuração no Servidor Zabbix (importação de Template)</h2>
Para poder utilizar do Fluig Monitor Pool DB comece importando o template <a href="https://github.com/rafaelbgil/zfluigmonitorpooldb/blob/master/zfluigmonitorpooldb-template.xml">zfluigmonitorpooldb-template.xml</a> para o servidor zabbix.
<hr>
<h2>Configuração no Cliente Zabbix (servidor a ser monitorado)</h2>
Para que os dados sejam obtidos e extraídos corretamente é necessário que o script <a href="https://github.com/rafaelbgil/zfluigmonitorpooldb/blob/master/zfluigmonitorpooldb.sh">zfluigmonitorjms.sh</a> esteja no diretório /bin, ou outro diretório ao qual o usuário zabbix(ou outro usuário que executa o agente do zabbix) tenha as permissões de leitura e execução, o seguinte exemplo poderia ser seguido para evitar problemas.
<ol>
<li>Crie um diretório para abrigar o script <a href="https://github.com/rafaelbgil/zfluigmonitorpooldb/blob/master/zfluigmonitorpooldb.sh">zfluigmonitorjms.sh</a> <br\> <code># mkdir -p /usr/local/zabbix/bin/</code></li>
<li>Copie o script para o diretório <br\> <code># cp zfluigmonitorjms.sh /usr/local/zabbix/bin/</code></li>
<li>Edite o script zfluigmonitorjms.sh alterando as variáveis abaixo:
<table>
<tr>
<td>IP_JBOSS</td>
<td>Informar o ip da interface de gerenciamento do jboss. ex(192.168.100.2)</td>
</tr>
<tr>
<td>PORTA_JBOSS</td>
<td>Informar porta de gerenciamento do jboss.(default 9999)</td>
</tr>
<tr>
<td>JBOSS_CLI</td>
<td>Informar onde se encontra o executavel jboss-cli.sh, recomendacao: informar o executavel que fica dentro do diretorio de instalacao do jboss do fluig, ex: /fluig/jboss/bin/jboss-cli.sh .</td>
</tr>
<tr>
<td>JAVA_HOME</td>
<td>Informar o diretorio da instalacao do java, recomendacao: informar o diretorio jdk que fica dentro do diretorio de instalacao do fluig, ex: /fluig/jdk-64 .</td>
</tr>
</table>
</li>
<li>Atribua as permissões corretas para o script e o diretório: <br/><code># chmod -R 750 /usr/local/zabbix/bin </code></li>
<li>Edite o arquivo de configuração do agent do zabbix (zabbix_agentd.conf) adicionando a linha:<br/><code>UserParameter=zfluigmonitorpooldb[*],/usr/local/zabbix/bin/zfluigmonitorpooldb.sh \$1</code></li>
<li>Edite o arquivo /etc/sudoers para que o usuário que executa o zabbix-agent (padrão usuário zabbix) execute o jboss-cli.sh com o usuário que roda o jboss do Fluig.</li>
<code># visudo</code> Este comando abrirá corretamente o /etc/sudoers para edição.
Adicione a linha abaixo ao final do arquivo.<br />
<code>zabbix ALL = (root) NOPASSWD: /usr/local/zabbix/bin/zfluigmonitorpooldb.sh</code> 
<b>Atenção</b> alterar o usuário caso o jboss rode com um usuário diferente do root.</li>
<li>Reinicie o agent do Zabbix no Servidor Cliente</li>
<li>Inclua o template <b>zfluigmonitorpooldb</b> no servidor monitorado via interface de administração Zabbix</li>
</ol>

<b>Abaixo segue a tela do gráfico.</b>
<a href="http://segurancadeti.com.br/wp-content/uploads/2016/03/filas-jms.png">
![Filas JMS Fluig Totvs](http://segurancadeti.com.br/wp-content/uploads/2016/03/filas-jms.png)</a>
