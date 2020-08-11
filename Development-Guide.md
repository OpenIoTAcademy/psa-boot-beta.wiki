Herkesin yine kendi branch i ile calismasi gerekiyor.

1. Lokal Master branchine gecin once :

> git checkout master

2. Remote Master branchindeki tum guncellemeleri lokal master branchiniz alin.

> git pull --rebase origin master

3. Son guncel lokal master'dan branchinizi yaratin. 
Branch ismi soyle olmalidir. T-{TicketNo}, yani Github da Issue no 12 ise, branch ismi T-12 olmalidir.

> git checkout -b T-12

4. Ticket da belirtilen gorevi tamamlayin ve degisikliklerinizi commit edin.

> git commit -am "Commit message"

Commit mesajin formati ise soyledir :
T-{TicketNo} : Ticket Description

5. Tum degisikleri remote a push edin

> git push origin T-12:T-12

(tabi yukaridaki branch ismi sizin branchiniz olmali)

6. sonra da Pull Request olusturun lutfen
