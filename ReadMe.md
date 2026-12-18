# TV Licensing proposal.
## Document details
| Document Version | Document date      |
| ---------------- | ------------------ |
| 1.0.0.0          | 2026-December-17th |

## Executive summary
### The problem statement 
TV Licensing spend millions of pounds on enforcement because the TV licence is not digitally tied to the licensee's ability to watch live TV. It is also, therefore, not always possible to prove evasion, which allows consumption without a mechanism for prosecution where appropriate. 

This has led to a fatally flawed household levy proposal that places an additional minimum liability of £100–£150 a year on exactly the people who can't afford it, and who are therefore currently opted out. Further, those who can't afford the fee are also unlikely to be able to afford a TV or internet streaming service in the first place, meaning that even with government assistance they are paying for a BBC they cannot use.

### Main goals
This proposal recommends 4 actions.
1) Establish digital TV Licensing infrastructure.
2) Introduce a legal requirement for TVs sold in the UK to require a digital TV licence before enabling Live TV features.
3) Introduce a legal requirement for digital broadcasters of live TV to require a digital TV licence.
4) Revoke the household levy proposal.

### Benefits.
- It reduces the need for enforcement action because without a TV licence, live TV will not work. This saves the BBC money on enforcement and makes fee evasion near impossible.
- It is enforceable on TV, BBC iPlayer, and on other digital broadcasters serving the UK market.
- It is fair and aligns with the concept of a licence, granting access to media and infrastructure.
- It is an issue once (on activation), validate-locally design that minimises demand on TV Licensing infrastructure.

### Identified weaknesses.
 - Where a TV does not have internet, it cannot confirm ongoing licence validity. For this reason you cannot cancel within the lifetime of an offline licence (lifetime adjustable by use within a defined scope), and an online licence must automatically revalidate every 2 weeks.
 - The proposed fallback mechanism has protections against datetime spoofing. But they are limited by the fact that the TV is not guaranteed a trusted time source independent of the licence issue date and the elapsed time since activation counter.
 - Existing televisions should be patchable via a firmware update, but manufacturers will require an implementation period. Very old TVs may never receive a patch, but could receive TV through external supplementary hardware.

### Legal
- Regulation would need to require TV manufacturers to support the licence.
- Regulation would need to require digital broadcasters of live TV to support the licence.

### Why a household levy is not necessary.
With fee evasion blocked, the BBC will be able to redirect funds from enforcement activities and will receive the money due under the licence fee. This both increases income and cuts long-term expenditure.

Litigation costs will also decrease as TV Licensing will only have to prosecute for wilful evasion through offline-licence sharing. Offline-licence sharing is an attack where a licensee uses an offline licence to activate multiple TVs across multiple households. However, the attack is legally risky for the licensee as they risk being detected if the TVs are ever connected to the internet, even if done after licence expiry.

## The Technical details
### Outline
This proposal recommends the instantiation of an OAuth-based authentication system that issues a JWT (JSON Web Token) style token. This cryptographically signed token acts as a digital licence allowing a TV to verify that it is activated with a valid TV licence, with only periodic communication with TV Licensing servers. 

### Internet issued licences
Issuance can occur over the internet following an OAuth login to a TV Licensing account with a valid licence, where TVs are connected to the internet. Where a TV is activated with an internet licence, it should check with TV Licensing every 2 weeks to ensure the licence wasn't cancelled after issuance. If the licensee requests a cancellation, the cancellation should become effective no sooner than the end of the 2-week window, and preferably at the start of the next calendar month.

Below is the TV Licensing flow.
[Figure 1]
```mermaid
flowchart TD
    A[TV setup/activation] --> B[TV Licensing sign-in]
    B --> | Skip activation | C[Continue without live TV]
    B --> |licensed| F{Validate signature and expiry}
    B --> |Unlicensed| D{Buy a licence or continue without live TV}
    D --> | Buy | E[Buy a TV licence]
    D --> | Don't buy | C
    F --> | Valid | G[Enable Live TV]
    F --> | Not valid | D
    E --> F

    classDef entry fill:#2d3748,stroke:#880088,stroke-width:3px,color:#ffffff
    classDef activation fill:#2d3748,stroke:#008800,stroke-width:3px,color:#ffffff
    classDef exit fill:#2d3748,stroke:#777700,stroke-width:3px,color:#ffffff

    class A entry
    class G activation
    class C exit
``` 

### Offline activation
Where TVs are not connected to the internet, the licensee can generate a licence file via their TV Licensing account. This file can then be transferred via a USB drive, or another delivery mechanism. 

As an anti-piracy protection the licence holder will not be permitted to cancel their TV licence within the validity period of the licence file and must prepay for the validity period. The licensee may select a validity period between 1 month and 1 year so they can decide between convenience and the ability to cancel. The licence shall contain the GUID of the licensee's TV Licensing account, so that if it is used to activate multiple TVs across different households those TVs can report back to TV Licensing where they are later connected to the internet. This creates a prosecution risk for anyone unlawfully sharing an offline licence. If multiple TVs report simultaneous use of the same offline licence, both the licensee and consuming households are identifiable.  

The TV should record the `licence` GUID, `licensee` GUID, and the licence `Expiry` date. This is to prevent the TV's datetime being used to permit reactivation with an expired licence. Implementers are also advised to consider how they might send a datetime signal from television broadcasters that can be used to validate the TV's internal datetime clock. Further, the TV can use the licence `Issued_At` time as a base, and count elapsed usage time + standby time as hardware support permits. This means it will eventually know that the licence must have expired even if the user tampers with the TV's clock.

### The token format
Below is an example token/licence. 
The signature is not cryptographically valid but demonstrates what a JWT-based licence would look like.
```JSON
{"licence":
    {
        "licence_Type": "Household",
        "licence": "b65789ea-da5f-4d3c-a539-039e1009f321",
        "licensee": "c2c8e1f3-4561-46b8-85ba-1e6dae2a763f",
        "Issued_At": 1797511526, /* Unix timestamp (Unix epoch time) as 64-bit integer. */
        "Issued_By": {
            "CN": "TV Licensing",
            "Server_Id": "4b090f61-aeba-4a61-8a46-8f80c16e1be1"
        },
        "Expiry": 1829047526 /* Unix timestamp (Unix epoch time) as 64-bit integer. */
    },
    "Signature": {
        "Signature": "Q7mK2vN9xP4rT6wY8zA1bC3dE5fG7hJ9kL2mN4pR6sT8uV0wX2yZ4aB6cD8eF0gH2iJ4kL6mN8pQ0rS2tU4vW6xY8zA==",
        "alg": "RS512"

    }
}
```
**Implementers MUST not accept alg=None**
### TV Firmware checks
#### Online
For the Online TV licence checks, the TV checks the `licence.licence`, `licence.Issued_At`, `licence.Expiry`, and `Signature.Signature` fields when it powers on or wakes from sleep. If they do not match the expected values or are invalid, the TV initiates the licensing flow (Figure 1).

Every 2 weeks the TV checks with TV Licensing using the `licence.licence` GUID to ensure the licence is not cancelled. If the licence is cancelled the TV initiates the licensing flow (Figure 1).

#### Offline
For the Offline TV licence checks, the TV checks the `licence.licence`, `licence.Issued_At`, `licence.Expiry`, and `Signature.Signature` fields when it powers on or wakes from sleep. If they do not match the expected values or are invalid, the TV prompts the user to reactivate.

Where a broadcast is being received with current datetime metadata, the TV should use this to validate its internal clock. If the internal clock is found to be inconsistent with multiple broadcasts the TV prompts the user to reactivate.

### Post-quantum
Compliant TVs must support `RS512 (RSA-4096 + SHA-512 + PKCS#1 v1.5)`, `ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87`. This allows for cryptographic agility and post-quantum readiness.