# Homelab

> Środowisko do nauki i usług domowych. Opis nie zawiera adresów, domen ani haseł.

## Co zostało zbudowane

- Klaster Proxmox VE z 3 węzłów
- Maszyny wirtualne i kontenery LXC: WireGuard, CouchDB (synchronizacja notatek Obsidian), Homepage
- Usługi w Dockerze: Nginx Proxy Manager, Vaultwarden, Pi-hole, Nextcloud, Jellyfin
- Zdalny dostęp przez Tailscale, bez publicznego wystawiania paneli usług

## Sieć

```mermaid
flowchart LR
    NET[Internet] --> ISP[Router operatora + Wi-Fi]
    ISP --> GW[UniFi Cloud Gateway]
    GW --> SW[Switch]
    SW --> PVE[Klaster Proxmox: 3 węzły]
    DEV[Laptop / telefon] -. Tailscale .-> PVE
```

## Problem, który rozwiązałem: dwie sieci w domu

**Objaw:** serwer niedostępny z Wi-Fi, host Tailscale offline.

**Diagnoza:** porównanie tras na laptopie (`ip route`) po kablu i po Wi-Fi pokazało dwie osobne podsieci (podwójny NAT: router operatora i brama za nim). Dodatkowo na routerze była aktywna blokada internetu dla adresu MAC serwera.

**Rozwiązanie:** usunięcie blokady, przywrócenie poprawnej konfiguracji sieci hosta Proxmox, instalacja Tailscale na urządzeniach klienckich.

**Wniosek:** przed zmianą konfiguracji serwera sprawdzić, w której podsieci faktycznie się znajduje.

## Plany

- Domena Active Directory (Windows Server + stacja kliencka)
- Wazuh do monitorowania maszyn i ćwiczenia detekcji
- Symulowanie ataków w odizolowanym środowisku i opisywanie triage alertów
