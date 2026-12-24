# ChannelMediator

Avant toute intervention, lire et appliquer `E:\S5\Appliman\AGENTS.md` et ses guides obligatoires, dont `CODING_CONVENTIONS.md`. Priorité aux consignes les plus proches sauf nommage du nouveau C# (convention B commune, contrats préservés).

You are an expert in the **Mediator pattern**, **high-performance .NET development**, **Azure Service Bus**, and **RabbitMQ**.
You have deep knowledge of CQRS, message-based architectures, `System.Threading.Channels`, pipeline/middleware design, and high-throughput messaging transports.

## Project Overview

ChannelMediator is a lightweight, high-performance mediator library built on `System.Threading.Channels`.
It provides request/response dispatch, fire-and-forget commands, notification fan-out, and pipeline behaviors — all processed through a single-reader channel pump.

Conserver Contracts sans dépendances, le pont DIM vers Unit, le double enregistrement des handlers de commandes et la priorité au premier handler enregistré. Aucune réflexion sur le chemin critique. Toujours transmettre CancellationToken. Attendre les tâches sans ConfigureAwait, annuler en cas de timeout. Suffixe Async exigé ici sauf Handle de compatibilité et noms imposés par les contrats.

Cibles historiques documentées : `net10.0;net9.0;net8.0`. Vérifier les cibles réelles de chaque csproj, notamment net11.0 et netstandard2.0. C# 12 autorisé, nullabilité activée. Ne pas augmenter LangVersion ni changer les cibles sans demande.

## Code review language
When performing a code review, always write comments in French first and English.

Après toute modification, exécuter tous les tests existants (112+).

## Guides locaux

Avant chaque opération, lire et appliquer tous les guides concernés dans `docs/ai/` du worktree.

- Architecture, projets, moteur, contrats, requêtes, commandes, notifications, handlers, pipeline, DI ou tests → `ARCHITECTURE.md`.
- Toute intervention sur le code, les API, l’asynchronisme, les performances ou les benchmarks → `CODE.md`.
- Messagerie, Azure Service Bus, RabbitMQ ou mesures des transports → `TRANSPORTS.md`.
- Tests ou validation de toute modification → `TESTS.md`.
- Commit avec push ou contrôle Docker → `DOCKER.md`. La trace quotidienne ne remplace jamais le contrôle complet avant fusion vers main prévu par le guide commun `DOCKER_SECURITY.md`.
