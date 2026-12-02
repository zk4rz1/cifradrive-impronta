# Porta dell'impronta di CifraDrive Web

Una sola pagina statica (`index.html`), pubblicata con GitHub Pages su
<https://zk4rz1.github.io/cifradrive-impronta/>.

CifraDrive Web gira dentro il riquadro di Google Apps Script, dove il browser non permette
WebAuthn (impronta, PIN, Windows Hello). Quando serve, CifraDrive Web apre questa pagina in una
finestra a parte: dopo l'impronta o il PIN l'autenticatore del dispositivo ricava un segreto
(estensione PRF di WebAuthn) che torna solo alla finestra che l'ha aperta.

- Il segreto dipende anche dall'origine di chi chiede: un'altra pagina che aprisse questa porta
  otterrebbe un segreto diverso e inutile.
- La pagina non conserva niente e non parla con nessun server.
- Il sorgente di riferimento è in `/work/CifraDrive/web/porta/` (ServeJS).
