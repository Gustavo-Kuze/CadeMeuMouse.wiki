## Settings.Parser
Esta classe é a responsável por fazer a tradução dos dados salvos e do objeto <a href="https://github.com/Gustavo-Kuze/CadeMeuMouse/wiki/Documenta%C3%A7%C3%A3o-SettingsModel">SettingsModel</a>; seja para salvá-los ou carregá-los, para memória, ou para a classe FrmSettings.

### Método createSettingsIfNeeded
Este método faz a verificação se o arquivo de configurações já existe na pasta resources, assim como a existência da própria pasta. Caso o arquivo ainda não tenha sido gerado, ele é criado com as configurações padrão _hardcoded_. Após fazer essa verificação e gerar o arquivo, se necessário, ele chama o método load para que os dados sejam copiados para a memória.

### Método save(SettingsModel)
Esse método recebe um objeto SettingsModel como parâmetro, e faz a conversão do mesmo para um arquivo JSON, utilizando a bibliotéca <a href="https://www.newtonsoft.com/json">Json.NET</a>

### Método load
Esse método e faz a conversão do faz a leitura dos dados do arquivo de configurações, usando também a bibliotéca Json.NET, e retorna um SettingsModel com estes dados.