**Relatório de Avaliação de Segurança: Exposição de Dados via FTP Anônimo**  

---

### **O Cenário e o Objetivo**  
A máquina "Fawn" é um exercício clássico de nível introdutório, mas carrega uma lição que se repete constantemente em ambientes corporativos reais: serviços legados mal configurados são, muitas vezes, a porta de entrada mais direta para vazamentos de dados. 

O objetivo deste laboratório não foi apenas "pegar a flag", mas sim documentar o raciocínio por trás de uma enumeração de rede eficiente. A ideia é mostrar como identificar, validar e extrair informações de um serviço exposto sem depender de ferramentas complexas ou exploits elaborados, apenas aplicando o básico bem feito.

---

### **Minha Abordagem**  
Sempre sigo a premissa de entender o terreno antes de pisar nele. Em vez de tentar ataques cegos, o foco foi em reconhecimento passivo e ativo, identificando a superfície de ataque e procurando por configurações padrão ou permissivas que o administrador do sistema possa ter deixado para trás.

---

### **O Processo na Prática**  

**1. Validação de Presença**  
O primeiro passo foi garantir que o alvo estava acessível na rede do laboratório. Um simples teste de conectividade via ICMP (`ping`) confirmou que a máquina estava respondendo, com um TTL que já indicava um sistema operacional baseado em Linux.

**2. Mapeamento da Superfície de Ataque**  
Com o alvo confirmado, parti para a enumeração de serviços utilizando o Nmap. A varredura foi direta, focando em descobrir versões e scripts padrão:
```bash
nmap -sC -sV <IP_DO_ALVO>
```
O retorno foi extremamente revelador. A porta 21/TCP estava aberta, rodando o serviço `vsftpd 3.0.3`. Mais importante ainda, o próprio Nmap destacou uma informação crítica na saída do script: *"Anonymous FTP login allowed"*. 

**3. Validação da Falha de Configuração**  
Sabendo que o login anônimo estava habilitado, a próxima etapa foi validar isso na prática. Utilizei o cliente FTP nativo do terminal para me conectar ao serviço:
```bash
ftp <IP_DO_ALVO>
```
Ao ser solicitado, utilizei as credenciais padrão para esse tipo de cenário: usuário `anonymous` e senha `anonymous` (ou apenas pressionando Enter). O servidor respondeu imediatamente com o código `230 Login successful`, confirmando o acesso não autenticado.

**4. Coleta do Artefato**  
Dentro do shell do FTP, o comando `ls` revelou o conteúdo do diretório raiz. Havia apenas um arquivo: `flag.txt`. Utilizei o comando `get flag.txt` para transferir o arquivo para a minha máquina local e, ao ler seu conteúdo com `cat`, a validação do laboratório foi concluída com sucesso.

---

### **Fluxo Visual da Operação**  
Para ilustrar como esse processo se desdobra de forma linear e lógica, montei este esquema simples:

<img width="818" height="4541" alt="fawn1" src="https://github.com/user-attachments/assets/1080a51b-12d3-4db9-bb87-6429d5567daf" />

---

### **Análise e Lições para o Mundo Real**  
Pode parecer um cenário simplificado, mas essa exata configuração é encontrada rotineiramente em varreduras de infraestrutura externa. Um servidor FTP esquecido, com login anônimo habilitado, pode ser a fonte de vazamento de backups, documentos internos ou até credenciais de outros sistemas.

Para quem está focando em **SOC Fundamentals** e operações defensivas, este laboratório reforça pontos cruciais:
- A enumeração correta (saber *o que* procurar e como interpretar a saída das ferramentas) muitas vezes elimina a necessidade de exploração complexa.
- Serviços de compartilhamento de arquivos devem ter o acesso anônimo desabilitado por padrão, a menos que haja uma necessidade de negócio explícita e controlada.
- O monitoramento de logs de acesso a serviços legados (como FTP) é essencial para detectar tentativas de reconhecimento ou exfiltração de dados.

---  
*Documento elaborado com foco em clareza técnica e aplicação prática, refletindo o raciocínio analítico aplicado em avaliações de segurança reais.*
