![DataLogger](https://user-images.githubusercontent.com/54585337/190859789-d5c648fb-39fd-4887-acbe-d6322f74bd9f.png)

## ⚙️ Instalação

### Para instalar em seu projeto usando [boss](https://github.com/HashLoad/boss):
```sh
$ boss install github.com/dliocode/datalogger
```

### Instalação Manual

Adicione as seguintes pastas ao seu projeto, em *Project > Options > Delphi Compiler > Search path*

```
../src/Core
../src/Providers
```

## Como usar

Existem duas maneiras diferentes de usar o DataLogger: 
Diretamente pelo ``` Logger ``` ou instanciando seu próprio ``` TDataLogger ```.

[Samples](https://github.com/dliocode/datalogger/tree/main/Samples)

O primeiro destina-se apenas a ser um log compartilhado conveniente para ser usado em todo o seu aplicativo, se você escolher.

* **Uses necessária**: 
```
uses DataLogger;
``` 

## Providers

Um **_provider_** serve essencialmente para armazenar seus logs. 
Cada instância de um TDataLogger pode ter vários **_providers_** configurados.

Aqui temos uma lista de todos os _providers_ disponíveis:

| Nome | Uses | Informações | 
 | ------ | ------ | --------- | 
 | [Axiom](https://axiom.co/) | DataLogger.Provider.Axiom | [Axiom]() | 
 | Console | DataLogger.Provider.Console | [Console](https://github.com/dliocode/datalogger/wiki/Provider-Console) | 
 | CSV | DataLogger.Provider.CSV | [CSV]() |  
 | [Datadog](https://www.datadoghq.com/) | DataLogger.Provider.Datadog | [Datadog]() |  
 | [Datalust](https://datalust.co/) | DataLogger.Provider.Datalust | [Datalust]() |  
 | [Discord](https://discord.com/developers/docs/resources/webhook) | DataLogger.Provider.Discord.Hook | [DiscordHook]() | 
 | [ElasticSearch](https://www.elastic.co/pt/what-is/elasticsearch) | DataLogger.Provider.ElasticSearch | [ElasticSearch]() | 
 | Email | DataLogger.Provider.Email | [Email]() | 
 | EventLog | DataLogger.Provider.EventLog | [EventLog]() | 
 | Events | DataLogger.Provider.Events | [Events]() | 
 | [Firebase](https://firebase.google.com/) | DataLogger.Provider.Firebase.RealtimeDatabase | [Firebase]() | 
 | [Grafana](https://grafana.com/) | DataLogger.Provider.Grafana.Loki<br />DataLogger.Provider.Grafana.OnCall.WebHook | [Grafana]() |  
 | [GraphJSON](https://graphjson.com/) | DataLogger.Provider.GraphJSON | [GraphJSON]() | 
 | ListBox | DataLogger.Provider.ListBox | [ListBox]() | 
 | ListView | DataLogger.Provider.ListView | [ListView]() | 
 | [Loggly](https://www.loggly.com/) | DataLogger.Provider.Loggly | [Loggly]() | 
 | [Logflare](https://logflare.app/) | DataLogger.Provider.Logflare | [Logflare]() | 
 | [Logstach](https://www.elastic.co/pt/logstash/) | DataLogger.Provider.Logstach | [Logstach]() | 
 | [Logtail](https://betterstack.com/logtail) | DataLogger.Provider.Logtail | [Logtail]() |  
 | [Logz](https://logz.io/) | DataLogger.Provider.Logz | [Logz]() |  
 | [Mailgun](https://www.mailgun.com/) | DataLogger.Provider.Mailgun.Api | [Mailgun]() |  
 | [Mailjet](https://www.mailjet.com/) | DataLogger.Provider.Mailjet.Api | [Mailjet]() |  
 | [Mattermost](https://mattermost.com/) | DataLogger.Provider.Mattermost<br />DataLogger.Provider.Mattermost.Hooks | [Mattermost]() <br /> [MattermostHook]() | 
 | Memo | DataLogger.Provider.Memo | [Memo]() | 
 | Memory | DataLogger.Provider.Memory | [Memory]() | 
 | [MongoDB](https://www.mongodb.com) | DataLogger.Provider.MongoDB.Cloud | [MongoDB]() |  
 | [NewRelic](https://newrelic.com) | DataLogger.Provider.NewRelic | [NewRelic]() |  
 | Notification | DataLogger.Provider.Notification | [Notification]() | 
 | [Novu](https://novu.co/) | DataLogger.Provider.Novu | [Novu]() |   
 | OutputDebugString | DataLogger.Provider.OutputDebugString | [OutputDebugString]() | 
 | [PaperTrail](https://papertrailapp.com) | DataLogger.Provider.PaperTrail | [PaperTrail]() | 
 | [Postmark](https://postmarkapp.com) | DataLogger.Provider.Postmark.Api | [Postmark]() | 
 | [RabbitMQ](https://github.com/danieleteti/delphistompclient) | DataLogger.Provider.RabbitMQ | [RabbitMQ]() | 
 | [Redis](https://github.com/danieleteti/delphiredisclient) | DataLogger.Provider.Redis | [Redis]() | 
 | Rest | DataLogger.Provider.REST.HTTPClient<br />DataLogger.Provider.REST.Indy<br />DataLogger.Provider.REST.NetHTTPClient | [Rest]() | 
 | RichEdit | DataLogger.Provider.RichEdit | [RichEdit]() | 
 | [Sematext](https://sematext.com/) | DataLogger.Provider.Sematext.Logs | [Sematext-Logs]() | 
 | [SendEmail](https://github.com/dliocode/sendemail) | DataLogger.Provider.SendEmail | [SendEmail]() | 
 | [SendGrid](https://sendgrid.com/) | DataLogger.Provider.SendGrid.WebApi | [SendGridWebApi]() | 
 | [Slack](https://slack.com/) | DataLogger.Provider.Slack | [Slack]() | 
 | [Splunk](https://www.splunk.com/) | DataLogger.Provider.Splunk | [Splunk]() | 
 | Socket | DataLogger.Provider.Socket | [Socket]() | 
 | SysLog | DataLogger.Provider.SysLog | [SysLog]() | 
 | [Telegram](https://core.telegram.org/) | DataLogger.Provider.Telegram | [Telegram]() | 
 | TextFile | DataLogger.Provider.TextFile | [TextFile]() | 
 | [Twilio](https://www.twilio.com/) | DataLogger.Provider.Twilio.SMS<br />DataLogger.Provider.Twilio.WhatsApp | [Twilio]() |  

## Dependências

Essas dependências se dá quando utilizado alguns _providers_

 | Provider | Dependence | 
 | ---------- | ------------ | 
 | DataLogger.Provider.RabbitMQ | [RabbitMQ](https://github.com/danieleteti/delphistompclient) | 
 | DataLogger.Provider.Redis | [Redis](https://github.com/danieleteti/delphiredisclient) | 
 | DataLogger.Provider.SendEmail | [SendEmail](https://github.com/dliocode/sendemail) | 