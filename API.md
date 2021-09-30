## API
### Controller
Die Controller für die API befinden sich in dem Namespace ```api/v1``` und erben jeweils von dem BaseController in diesem Namespace.

Before Action `     before_action do
        authenticate_cookie
      end`

vor jeder Action die nur als eingeloggter Nutzer funktionieren soll

### Route
Alle Routen für die API befinden sich in dem Namespace ```api/v1```

