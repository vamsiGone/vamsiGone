<div align="center">

<img src="./assets/banner.svg" width="100%" alt="Vamsi G, .NET Core Backend Developer" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=90EE90)](https://linkedin.com/in/vamsi-g-3a18ba278)
[![Email](https://img.shields.io/badge/Email-0D1117?style=for-the-badge&logo=gmail&logoColor=90EE90)](mailto:vamsi.g@intellicredence.com)
[![GitHub](https://img.shields.io/badge/GitHub-0D1117?style=for-the-badge&logo=github&logoColor=90EE90)](https://github.com/vamsiGone)
![Views](https://komarev.com/ghpvc/?username=vamsiGone&style=for-the-badge&color=2ea043&label=VIEWS)

</div>

## `> about.cs`

```csharp
public sealed record Developer
{
    public string Name  => "Vamsi G";
    public string Role  => ".NET Core Backend Developer";

    public string[] Architecture =>
        ["Clean Architecture", "DDD", "Modular Monolith", "Vertical Slice"];

    public string[] Stack =>
        ["ASP.NET Core", "EF Core", "SQL Server", "PostgreSQL",
         "RabbitMQ", "Docker", "GitHub Actions", "OpenTelemetry"];

    public string Motto => "Code. Scale. Optimize. Repeat.";
}
```

## `> how_i_build`

```mermaid
flowchart LR
    C([Client]) --> API[ASP.NET Core API]
    subgraph Monolith [Modular Monolith]
        API --> O[Orders]
        API --> U[Users]
        API --> B[Billing]
    end
    O & U & B --> DB[(SQL Server / PostgreSQL)]
    O -. events .-> MQ{{RabbitMQ}}
    MQ -.-> B
    API -. traces .-> OT[OpenTelemetry]
```

## `> tech_stack`

<div align="center">

<img src="https://skillicons.dev/icons?i=cs,dotnet,rabbitmq,postgres,mongodb,mysql,docker,azure,gcp,githubactions&theme=dark&perline=10" alt="Backend, data and cloud" />

<br/><br/>

<img src="https://skillicons.dev/icons?i=angular,ts,js,html,css,tailwind,bootstrap,git,github,figma&theme=dark&perline=10" alt="Frontend and tools" />

</div>

<details>
<summary><b>More in the toolbox</b></summary>
<br/>

Java · C · C++ · PHP · jQuery · Swagger · Postman · Cloudflare · Firebase · Netlify · Heroku · Canva

</details>

## `> current_focus`

| | |
|---|---|
| 🧱 **Modular monoliths** that are ready to split | 🧠 **Advanced DDD** patterns |
| 📨 **Event-driven** design with RabbitMQ | 📊 **Observability** with OpenTelemetry |
| ☁️ **Cloud-native** backend engineering | ⚡ **Performance** and system design |

## `> telemetry`

<div align="center">

<img src="https://streak-stats.demolab.com?user=vamsiGone&hide_border=true&background=0D1117&stroke=30363D&ring=ADFF2F&fire=ADFF2F&currStreakNum=F0F6FC&sideNums=F0F6FC&currStreakLabel=90EE90&sideLabels=90EE90&dates=7D8590" alt="Contribution streak" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=vamsiGone&hide_border=true&bg_color=0D1117&color=90EE90&line=ADFF2F&point=F0F6FC&area=true" width="100%" alt="Activity graph" />

<img src="https://raw.githubusercontent.com/vamsiGone/vamsiGone/output/snake.svg" width="100%" alt="Contribution snake" />

</div>

## `> open_to_collaborate`

`Enterprise backends` `Clean Architecture` `ASP.NET Core APIs` `Distributed systems` `Cloud & DevOps` `Open source`
