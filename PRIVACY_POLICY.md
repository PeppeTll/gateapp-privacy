# Privacy Policy — GateApp

**Ultimo aggiornamento:** 6 giugno 2026

## Introduzione

GateApp ("l'app") è un'applicazione Android che consente di aprire un cancello GSM tramite invio e ricezione di SMS. Questa informativa descrive quali dati l'app tratta e come vengono utilizzati.

## Dati trattati

### Configurazione cancello
- **Numero di telefono del cancello** e **comando SMS** inseriti dall'utente nelle configurazioni.
- Salvati localmente sul dispositivo in SharedPreferences.
- Non vengono trasmessi a server esterni.

### SMS
- L'app **invia** un SMS al numero configurato quando l'utente tocca il widget.
- L'app **legge** gli SMS in arrivo **solo** per riconoscere la conferma dal numero del cancello, e **solo** mentre il widget è in stato "In apertura".
- Gli SMS non vengono archiviati, analizzati per marketing o inviati a terze parti.

### Dati non raccolti
- Nessun account utente
- Nessuna analytics di terze parti integrata
- Nessun server backend dell'app
- Nessuna raccolta di posizione, contatti o altri dati del dispositivo

## Permessi Android

| Permesso | Motivo |
|----------|--------|
| SEND_SMS | Invio automatico del comando al cancello |
| RECEIVE_SMS | Lettura della risposta di conferma dal cancello |
| SCHEDULE_EXACT_ALARM | Timeout per ripristinare lo stato del widget |

## Conservazione

I dati di configurazione restano sul dispositivo finché l'utente non li modifica o disinstalla l'app.

## Condivisione con terze parti

L'app non condivide dati con terze parti. Gli SMS transitano tramite l'operatore telefonico dell'utente secondo le condizioni del contratto mobile.

## Diritti dell'utente

L'utente può in qualsiasi momento:
- Modificare o eliminare numero e comando nelle configurazioni
- Revocare i permessi SMS dalle impostazioni Android
- Disinstallare l'app

## Contatti

Per domande sulla privacy: peppetll@gmail.com

## Modifiche

Eventuali aggiornamenti a questa policy saranno pubblicati in questa pagina con data di revisione aggiornata.

---

**Nota per Play Console — Data safety:**
- Dati raccolti: numero telefono (fornito dall'utente, locale), contenuto SMS (elaborato localmente, non memorizzato)
- Dati condivisi: nessuno
- Crittografia in transito: dipende dall'operatore SMS
- Eliminazione: disinstallazione app o modifica configurazione
