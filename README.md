# Arquitetura AWS: EC2 + EBS + S3 + Lambda

## 📖 História
No **Ateliê Criart**, começamos a receber muitos arquivos de clientes (imagens e PDFs de cardápios, convites e logos).  
No início, tudo era salvo manualmente em um computador pessoal, mas isso causava problemas: arquivos se perdiam, o computador ficava cheio e não havia automação para gerar versões otimizadas ou extrair textos.  

Para resolver isso, nasceu a ideia: **migrar para a AWS**.  
A arquitetura foi pensada para ser simples, automatizada e com baixo custo, usando **EC2, EBS, S3, Lambda, IAM e Security Groups**.

---

## ⚙️ Como funciona
1. **EC2**: servidor principal que recebe os uploads e faz conversões pesadas.  
2. **EBS**: volume anexado ao EC2, usado para armazenar temporários e cache.  
3. **S3**: repositório central onde ficam os originais e os processados.  
4. **Lambda**: dispara automaticamente quando um novo arquivo chega no S3, processa e salva de volta.  
5. **IAM**: define as permissões de acesso entre os serviços (EC2 e Lambda só acessam o que precisam).  
6. **Security Group (SG)**: firewall que protege a instância EC2, controlando portas e acessos.  

---

## 🔄 Fluxo dos Arquivos
1. A cliente envia um arquivo pela aplicação rodando no **EC2**.  
2. O **EC2** valida e salva o arquivo no **S3**.  
3. O **S3** dispara um evento que chama a **Lambda**.  
4. A **Lambda** processa (gera miniaturas, extrai texto, cria metadados) e grava o resultado no **S3** novamente.  

---

## 🚀 Benefícios
- **Centralização**: todos os arquivos ficam seguros no S3.  
- **Automação**: eventos do S3 chamam a Lambda automaticamente.  
- **Escalabilidade**: fácil crescer sem grandes mudanças.  
- **Custo sob controle**: só paga pelo que usa (servidor mínimo + funções Lambda).  
