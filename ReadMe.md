# TV Licensing proposal.
## Document details
| Document Version | Document date      |
| ---------------- | ------------------ |
| 1.0.0.0          | 2026-December-17th |

## Executive summery
### Main goals
This proposal recomends 3 actions.
1) Establish digital TV licensing infrustructure.
2) Introduce a legal requirement for TV sold in the UK to require a digital TV licesnse before enabling Live TV features.
3) Revoke the household levy proposal.

### Benfits.
- It reduces the need for enforcement action because without a TV license, live TV will not work. This saves the BBC money on enforcement and makes fee evasion near impossible.
- It is enforceable on both TV and BBC iPlayer.
- It is fair and aligns with the cocept of a license, granting access to meadia and infrustrucutre.
- It is an issue once (on activation), validate regularly design that minimises demand on TV licensing infrustrucutre.

### Identified weaknesses.
 - Where a TV does not have internet, it cannot confirm ongoing license validity. For this reason you cannot cancelle within the liftime of an ofline license (liftime adjustable by use within a defined scope), and an online license must automatically revaladate every 2 weeks.
 - The proposed fallback mechanism has protections against datetime spoofing. But they are limited by the fact that the TV is not guarenteed a trusted time source indipendant of the liceanse issue date and the elapse time since activation counter.
 - Existing televisions should be patchable via a firmware update, but manufacutres will require an implamentation period. Very old TVs may never recieve a patch, but could recieve TV through external suplimentry hardware.

### Legal
- Regulation would need to require TV manufactures to support the license.
- Regulation would need to require digital broadcasters of live TV to support the license.

### Why a household levy is not neccasery.
With fee evasion bloacked the BBC will be able to redirect funds from the enforcement activites and will receive the money due under the license fee. This both increases income and cuts long term expenditure.

Litigation cost will also decrease as the TV licensing will only have to prosecute for willful evasion through ofline-license sharing. An attack where a license uses a offline license to activate multiple TVs across multiple households. However, the attack is legaliy risky for the licensee as they risk being detected if the TVs are ever connected to the internet, even if done after license expiry.

## The Technical details
### Outline
This proposal recomends the instaciation of a OAuth based authentication system that issues a JWT (JSON WEB TOKEN) style token. This cryptographicaly signed token acts as a digital licnese allowing a TV to verify that it is activated with a valid TV license, with only periodic comunication with TV Licensing servers. 

### Internet issued licenses
Issuance can occure over the internet following an OAuth login to a TV licensing account with a valid license, where TVs are connected to the internet. Where a TV is activated with an internet licese, it should check with TV licensing every 2 weeks to ensure the license wasn't cancelled after issuance. If the Licensee request a cancellation, the cancellation should become effective no sooner than the end of 2 week window, and prefrebly at the start of the next calender month.

Below is the TV licensing flow.
[Figure 1]
```mermaid
flowchart TD
    A[TV settup/activation] --> B[TV licensing sign-in]
    B --> | Skip activation | C[Continue without live TV]
    B --> |Licensed| F{Validate signiture and expiry}
    B --> |Unlicensed| D{Buy a license or continue without live TV}
    D --> | Buy | E[Buy a TV license]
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
Where TVs are not connected to the internet, the licensee can generate a license file via their TV licensing account. This file can then be transfered via a USB Drive, or another delivery mechanism. 

As an anti-piracy pretection the license holder will not be permitted to cancel their TV license within the validity period of the license file and must prepay for the validity period. The licensee may select a validity period between 1 month and 1 year so they can decide between convinance and the ability to cancel. The license shall contain the GUID of the licensee's TV licensing account, so that if it is used to activate multiple TVs accross different housholds those TVs can report back to TV licenseing where they are later connected to the internet. This creates a prosecution risk for anyone unlawfuly sharing an offline license. If multiple TVs report simultainious use of the same ofline license, both the licensee and consuming households are identifiable.  

The TV should record the `Licnese` GUID, `Licensee` GUID, and the license `Expiry` date. This is to prevent the TVs datetime being used to permit reactivation with an expired license. Implamentors are also advised o consider how they might send at datetime signal from telivision broadcasters that can be used to validate the TV's internal datetime clock. Furhter the TV can use the license `Issued_At` time as a base, and count elapsed useage time + standby time as hardware support permits. This means it will eventaly know that the license must have expired even if the user tampers with the TV's clock.

### The token format
Below is an example token/license. 
The signiture is not cryptographicly valid but demonstraties what a JWT based license would look like.
```JSON
{"License":
    {
        "License_Type": "Household",
        "License": "b65789ea-da5f-4d3c-a539-039e1009f321",
        "Licensee": "c2c8e1f3-4561-46b8-85ba-1e6dae2a763f",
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
**Implamenters NUST not acept alg=None**
### TV Firmware checks
#### Online
For the Online TV license checks the TV checks the `License.Licnese`, `License.Issued_At`, `License.Expiry`, and `Signature.Signature` fields when it powers on or wakes from sleep. If they do not match the expected values or are invalid, the TV iniciates the licensing flow (Figure 1).

Every 2 weeks the TV checks with TV licensing using the `License.Licnese` GUID to ensure the license is not cancelled. If the license is cancelled the TV iniciates the licensing flow(Figure 1).

#### Offline
For the Online TV license checks the TV checks the `License.Licnese`, `License.Issued_At`, `License.Expiry`, and `Signature.Signature` fields when it powers on or wakes from sleep. If they do not match the expected values or are invalid, the TV prompt the user to reactivate.

Where a broadcast is being recieved with current datetime metadata, the TV should use this to validate its internal clock. If the internal clock is found to be inconsitant with multiple broadcasts the TV prompt the user to reactivate.

### Post-quantum
Compliant TVs must support `RS512 (RSA-4096 + SHA-512 + PKCS#1 v1.5)`, `ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87`. This allows for cryptographic agility and post-quantum readiness.