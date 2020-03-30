# ChatTCP

## IN COSA CONSISTE IL PROGETTO?
Il progetto consiste nel realizzare una **ChatTCP** in cui più utenti possano collegarsi ad uno stesso Server; perciò il progetto consente di creare un gruppo dove più utenti possono scambiarsi messaggi.

## COME FUNZIONA?
La connessione tra un Client e un Server viene stabilita tramite un Socket, il quale crea un canale di connessione.

### CLIENT
Il Client ha due classi chiamate "**ClientTCP**" e "**ThreadAscolto**". 
*  La classe "ClientTCP", la quale contiene il main, chiede l'indirizzo IP del Server, il numero di porta dove si appoggia e l'username dell'utente. Con l'indirizzo IP e il numero di porta viene creato un Socket; all'interno del main viene inizializzato un Thread, il quale rimarrà in ascolto dei messaggi provenienti dal Server. All'utente è permesso la scrittura dei messaggi da inviare al Server, questa azione è possibile solo attraverso i due flussi "**PrintWriter**" e "**BufferedReader**" che permettono di gestire i caratteri dei messaggi. 
* La classe "ThreadAscolto" permette di gestire i flussi dei messaggi provenienti dal Server attraverso il metodo "**run**"; il flusso "BufferedReader" in questa classe permette di creare un buffer dove contenerà i messaggi ricevuti dal Server.

### SERVER
Il Server ha tre classi chiamate "**ServerTCP**", "**SocketWorker**", "**GestoreMessaggi**". 
* LA classe "ServerTCP", la quale contiene il main, chiede il numero di porta all'utente sulla quale vuole che resti in ascolto; anche nel server la comunicazione viene stabilita attraverso un socket. Al''interno della classe viene creato un oggetto "SocketWorker" il quale gestirà un singolo client, per questo ogni client ha un suo thread. 
* la classe "SocketWorker" implementa il metodo "run" il quale viene lanciato subito dopo la creazione di un nuovo thread. Questa classe oltre ad implementare l'interfaccia Runnable, implementa anche le interfacce "InvioMessaggio" e "RiceviMesssaggio" che sono utili ai worker per inviare e notificare l'arrivo di messaggi ed è per questo che sono essenziali per gestire la comunicazione.
* La classe "GestoreMessaggi" permette ai vari worker di gestire la comunicazione tra di loro. All'interno del costruttore viene richiamato il metodo "AggiungiClient" il quale inserirà all'interno di un arrayList tutte le informazioni del client,perciò l'arrayList funziona da contenitore. 

## IL PROTOCOLLO TCP
Il protocollo TCP è costituita da Clients che richiedono un servizio, che possono essere di connessione o di informazioni, ad un Server, fornitore del servizio stesso. 
Il protocollo TCP garantisce un trasporto affidabile del pacchetto. In particolar modo si dice che esso garantisca un trasporto:
*  **Orientato alla connessione**: prima dell'inizio di qualsiasi trasmissione, il protocollo TCP stabilisce tra i due host una connessione, ovvero un canale privilegiato sul quale veicolare i pacchetti. La connessione si costituisce di più sessioni, ovvero viene sospesa quando non vengono rilevati pacchetti in arrivo o in partenza. 
* **Senza errori**: a livello di bit, il pacchetto non deve subire cambiamenti o modifiche compromettenti l'informazione.
* **Senza perdite**: se una singola informazione è distribuita in più di un pacchetto, essa non deve subire perdite, ovvero il protocollo deve assicurare che tutti i pacchetti arrivino a destinazione. 
* **In ordine**: i pacchetti devono partire ed arrivare con un ordine prestabilito, affinché l'informazione non sia inconsistente. 
