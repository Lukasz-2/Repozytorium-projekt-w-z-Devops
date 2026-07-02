# Repozytorium-projekt-w-z-Devops

Niniejsze repozytorium jest **synchronizowaną kopią** repozytorium Azure DevOps:

> `https://dev.azure.com/t-komp/tkomp-templates-test/_git/tkomp-templates-test`

Synchronizacja odbywa się automatycznie co godzinę za pomocą GitHub Actions (workflow `sync-from-azure-devops.yml`).  
Można ją również wywołać ręcznie z zakładki **Actions → Sync from Azure DevOps → Run workflow**.

## Wymagana konfiguracja

Przed uruchomieniem synchronizacji należy dodać sekret w ustawieniach repozytorium GitHub:

| Nazwa sekretu        | Opis                                                              |
|----------------------|-------------------------------------------------------------------|
| `AZURE_DEVOPS_PAT`   | Personal Access Token (PAT) z Azure DevOps z uprawnieniem **Code (Read)** dla organizacji `t-komp` |

Jak dodać sekret:  
**Settings → Secrets and variables → Actions → New repository secret**