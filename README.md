## Voici mon diagramme des réponses de l'Ex2a ainsi qu'une courte conclusion

```mermaid
flowchart LR

    A["EX2A - ALL THE THINGS YOU DO<br/>Enquête réalisée auprès de 3 personnes<br/>Étude des activités quotidiennes<br/>et de l'utilisation de l'intelligence artificielle"]

    A --> P1
    A --> P2
    A --> P3

    P1["PERSONNE 1<br/>Communication, informatique et sociologie"]
    P2["PERSONNE 2<br/>Commerce, vente et design"]
    P3["PERSONNE 3<br/>Santé, social et commerce"]

    P1 --> P1A
    P1 --> P1B
    P1 --> P1C

    P1A["PROFIL PROFESSIONNEL<br/><br/>La personne est salariée et étudiante.<br/>Elle possède entre 1 et 3 ans<br/>d'expérience professionnelle."]

    P1B["ACTIVITÉS ET PRÉFÉRENCES<br/><br/>Elle recherche des informations chaque jour.<br/>Elle organise quotidiennement son travail.<br/>Elle communique par mails et messages.<br/>Elle rédige régulièrement des documents.<br/><br/>Elle apprécie les interactions humaines,<br/>l'organisation et la résolution de problèmes.<br/>Elle apprécie moins les tâches routinières.<br/><br/>Les tâches répétitives représentent<br/>entre 21 et 40 % de son temps."]

    P1C["UTILISATION DE L'IA<br/><br/>Elle utilise l'IA tous les jours.<br/>Elle s'en sert pour rédiger des textes,<br/>rechercher et synthétiser des informations,<br/>trouver des idées et organiser son travail.<br/><br/>Elle souhaite automatiser davantage<br/>les tâches répétitives tout en conservant<br/>les relations humaines et la créativité."]

    P2 --> P2A
    P2 --> P2B
    P2 --> P2C

    P2A["PROFIL PROFESSIONNEL<br/><br/>La personne poursuit des études<br/>et travaille en alternance ou en stage.<br/>Elle possède entre 1 et 3 ans<br/>d'expérience professionnelle."]

    P2B["ACTIVITÉS ET PRÉFÉRENCES<br/><br/>Elle communique quotidiennement.<br/>Elle réalise des activités créatives.<br/>Elle organise son travail et participe<br/>à différents projets collectifs.<br/><br/>Elle apprécie la création,<br/>les échanges humains et les activités pratiques.<br/>Elle aime moins les analyses et l'organisation.<br/><br/>Les tâches répétitives représentent<br/>entre 41 et 60 % de son temps."]

    P2C["UTILISATION DE L'IA<br/><br/>Elle utilise l'IA tous les jours.<br/>Elle s'en sert pour rédiger et reformuler,<br/>rechercher des informations,<br/>réaliser des synthèses et trouver des idées.<br/><br/>Elle aimerait déléguer à l'IA<br/>les tâches répétitives et administratives,<br/>ainsi que certaines tâches de planification.<br/><br/>Elle souhaite préserver la créativité<br/>et les interactions humaines."]

    P3 --> P3A
    P3 --> P3B
    P3 --> P3C

    P3A["PROFIL PROFESSIONNEL<br/><br/>La personne est salariée et bénévole<br/>dans une association ou organisation.<br/>Elle possède entre 4 et 10 ans<br/>d'expérience professionnelle."]

    P3B["ACTIVITÉS ET PRÉFÉRENCES<br/><br/>Elle recherche des informations chaque jour.<br/>Elle organise quotidiennement son activité.<br/>Elle communique, participe à des réunions<br/>et réalise des tâches administratives.<br/>Elle encadre ou forme d'autres personnes.<br/><br/>Elle apprécie les échanges humains,<br/>l'organisation et la résolution de problèmes.<br/>Elle apprécie moins les activités créatives.<br/><br/>Elle a sélectionné deux fourchettes<br/>pour les tâches répétitives :<br/>41 à 60 % et 61 à 80 %."]

    P3C["UTILISATION DE L'IA<br/><br/>Elle utilise l'IA plusieurs fois par semaine.<br/>Elle s'en sert pour rédiger des documents,<br/>rechercher et analyser des informations,<br/>réaliser des synthèses et générer des idées.<br/><br/>Elle souhaiterait utiliser davantage<br/>l'IA pour les tâches administratives<br/>et la rédaction de documents.<br/><br/>Elle souhaite préserver<br/>la communication humaine."]

    A --> S

    S["SYNTHÈSE DES TROIS RÉPONSES"]

    S --> S1
    S --> S2
    S --> S3
    S --> S4

    S1["ACTIVITÉS COMMUNES<br/><br/>Les trois personnes recherchent<br/>régulièrement des informations.<br/>Elles organisent leur emploi du temps.<br/>Elles communiquent quotidiennement<br/>et participent à des projets collectifs."]

    S2["USAGES DE L'IA<br/><br/>Deux personnes utilisent l'IA<br/>tous les jours.<br/>Une personne l'utilise<br/>plusieurs fois par semaine.<br/><br/>Les trois utilisent l'IA pour :<br/>- Rédiger et reformuler des textes<br/>- Rechercher des informations<br/>- Analyser et synthétiser<br/>- Générer de nouvelles idées"]

    S3["ATTENTES ET LIMITES<br/><br/>Deux personnes souhaitent automatiser<br/>davantage les tâches répétitives.<br/>Deux souhaitent faciliter<br/>les tâches administratives.<br/><br/>Les trois veulent préserver<br/>la communication humaine.<br/>Deux souhaitent également<br/>préserver les activités créatives."]

    S4["CONCLUSION GÉNÉRALE<br/><br/>Les trois personnes utilisent déjà<br/>régulièrement l'intelligence artificielle.<br/><br/>Elle leur permet de faciliter<br/>certaines activités professionnelles,<br/>notamment la recherche, la rédaction<br/>et l'analyse d'informations.<br/><br/>Les répondants souhaitent néanmoins<br/>préserver les échanges humains.<br/><br/>L'IA apparaît davantage comme<br/>une aide que comme un remplacement<br/>complet des activités humaines."]

    classDef titre fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef personne1 fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef personne2 fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef personne3 fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef synthese fill:#e0f2fe,stroke:#0284c7,color:#075985
    classDef conclusion fill:#ffe4e6,stroke:#e11d48,color:#881337

    class A titre
    class P1,P1A,P1B,P1C personne1
    class P2,P2A,P2B,P2C personne2
    class P3,P3A,P3B,P3C personne3
    class S,S1,S2,S3 synthese
    class S4 conclusion
```
