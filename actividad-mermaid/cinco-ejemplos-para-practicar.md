## 4. Flujo con decisiones

```mermaid
flowchart TD
    ini([Inicio])
    val{Monto mayor a cero?}
    exc{Excede el saldo?}
    apl[Aplicar el abono]
    err1[Monto invalido]
    err2[Excede el saldo]
    fin([Fin])
    ini --> val
    val -->|No| err1
    val -->|Si| exc
    exc -->|Si| err2
    exc -->|No| apl
    err1 --> fin
    err2 --> fin
    apl --> fin
    style apl fill:#ff5d00,color:#fff
```

## 5. Secuencia

```mermaid
sequenceDiagram
    actor Rec as Recepcionista
    participant Web as App web
    participant Cob as Cobros
    participant Age as Agenda
    participant BD as Base de datos
    Rec->>Web: Registra un abono de 500
    Web->>Cob: abonar(cuenta, 500)
    Cob->>Age: Que servicio se atendio?
    Age-->>Cob: Consulta general
    Cob->>BD: Guarda el pago
    BD-->>Cob: Listo
    Cob-->>Web: Pago registrado
    Web-->>Rec: Muestra el nuevo saldo
```

## 6. Clases

```mermaid
classDiagram
    class CuentaDePaciente {
        -saldo: double
        -pagos: List~Pago~
        +abonar(monto) string
        +consultarSaldo() double
    }
    class Pago {
        -monto: double
        -fecha: Date
    }
    class Paciente {
        -nombre: string
        -especie: string
    }
    Paciente "1" --> "1" CuentaDePaciente : tiene
    CuentaDePaciente "1" --> "*" Pago : registra
```

## 7. Estados

```mermaid
stateDiagram-v2
    [*] --> Agendada
    Agendada --> Confirmada: el dueno confirma
    Agendada --> Cancelada: se cancela a tiempo
    Confirmada --> Atendida: llega a consulta
    Confirmada --> NoAsistio: no se presenta
    Atendida --> [*]
    Cancelada --> [*]
    NoAsistio --> [*]
```

## 8. Entidad-relacion

```mermaid
erDiagram
    PACIENTE ||--o{ CITA : tiene
    PACIENTE ||--|| CUENTA : tiene
    CITA ||--o| EXPEDIENTE : genera
    CUENTA ||--o{ PAGO : registra
    PACIENTE {
        int id
        string nombre
        string especie
    }
    CITA {
        int id
        date fecha
        string motivo
    }
    PAGO {
        int id
        decimal monto
        date fecha
    }
```
