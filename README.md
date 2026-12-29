# CertiVerse

**Diplomas and certificates that cannot be forged: institutions issue them on the blockchain, and any employer can check one in seconds, without an account.**

[![Live demo](https://img.shields.io/badge/Live_demo-open-000000?logo=vercel&logoColor=white)](https://certiverse-six.vercel.app)
[![Video](https://img.shields.io/badge/Video-watch-FF0000?logo=youtube&logoColor=white)](https://youtu.be/ODQYPxO_nQc)
![Solidity](https://img.shields.io/badge/Solidity-0.8.20-363636?logo=solidity&logoColor=white)
![Ethereum](https://img.shields.io/badge/Ethereum-Sepolia_testnet-3C3C3D?logo=ethereum&logoColor=white)
![IPFS](https://img.shields.io/badge/IPFS-Pinata-469EA2?logo=ipfs&logoColor=white)
![React](https://img.shields.io/badge/React-19-087EA4?logo=react&logoColor=white)

**[Watch the demo video](https://youtu.be/ODQYPxO_nQc)** to see the whole process, or **[check a sample certificate](https://certiverse-six.vercel.app/verify/98)** in the live app. The interface is in French.

![Student dashboard with three active certificates](docs/images/student-dashboard.png)

## Highlights

- **Impossible to alter:** each certificate is recorded by a smart contract on Ethereum, and its document is stored on IPFS.
- **Instant checks:** anyone can verify a certificate from its number or QR code, without a wallet or an account.
- **Single or batch issuing:** institutions create certificates one at a time or for a whole class.
- **Revocation:** an institution can cancel a certificate, and the change is visible to everyone.
- **Useful for students:** download certificates as PDFs, share them on LinkedIn, or give employers a link to a full profile.

## Architecture

![Architecture: users sign with MetaMask to use a smart contract on Ethereum, documents are stored on IPFS, and employers check certificates without a wallet](docs/images/architecture.svg)

There is no server or database. The React app talks directly to the smart contract and to IPFS.

**Issuing a certificate**

1. The institution fills in the student's details, and the app creates the document with its QR code.
2. The document is uploaded to IPFS, which returns a unique fingerprint of the file.
3. The institution signs the transaction with MetaMask, and the contract records the certificate with that fingerprint.
4. The certificate appears in the student's dashboard.

## Screenshots

**An employer checks a certificate, without an account**
![Verified certificate with its details](docs/images/verification.png)

**A sample certificate, with the QR code that leads to the check**
![Generated certificate document](docs/images/certificate.png)

**An institution's dashboard, just after issuing a certificate**
![Institution dashboard with a confirmed transaction](docs/images/institution-dashboard.png)

<details>
<summary><b>More: issuing a certificate, home page</b></summary>

**Issuing a certificate, step by step**
![Form for issuing a certificate](docs/images/issue-certificate.png)

**The home page**
![Home page](docs/images/home.png)

</details>

## The smart contract

The contract is in [`Contract.sol`](Contract.sol) and runs on the Sepolia test network at [`0xe6F2...3904`](https://sepolia.etherscan.io/address/0xe6F2C948A7Ae5F28C8DFc7DEe81b113f6fE33904).

| Function | Who can call it | What it does |
|---|---|---|
| `registerOrganization` | administrator | allows an institution to issue certificates |
| `revokeOrganization` | administrator | withdraws that permission |
| `issueCertificate` | active institution | records a new certificate |
| `revokeCertificate` | the institution that issued it | cancels a certificate |
| `getCertificate` | anyone | returns one certificate |
| `getStudentCertificates` | anyone | returns all the certificates of a student |
| `getOrganizationCertificates` | anyone | returns all the certificates of an institution |
| `getGlobalStats` | anyone | returns the platform's totals |

> [!NOTE]
> Everything on a blockchain is public, including the student's name and email. Use fictional details when testing.

## Run it

Requires Node.js 20 or later.

```bash
git clone https://github.com/DivineSpeed/certiverse.git
cd certiverse
npm install
cp .env.example .env
npm run dev                  # http://localhost:5173
```

To **check certificates**, set `VITE_CONTRACT_ADDRESS` in `.env` to the address of the demo contract:

```
VITE_CONTRACT_ADDRESS=0xe6F2C948A7Ae5F28C8DFc7DEe81b113f6fE33904
```

To **register institutions and issue certificates**, you need your own contract, because only its creator is the administrator:

<details>
<summary><b>Deploying your own contract</b></summary>

1. Install [MetaMask](https://metamask.io), select the Sepolia network, and get free test ETH from a [faucet](https://cloud.google.com/application/web3/faucet/ethereum/sepolia).
2. Open [Remix](https://remix.ethereum.org), paste the content of `Contract.sol`, and compile it with version `0.8.20`.
3. In *Deploy & Run*, choose *Injected Provider - MetaMask* and deploy.
4. Copy the contract's address into `VITE_CONTRACT_ADDRESS` in `.env`.
5. Create an API key on [Pinata](https://www.pinata.cloud) and copy its token into `VITE_PINATA_JWT`.

The Pinata token is included in the published app, so use one that can only upload files. If you change the contract's code, also replace `src/utils/ContractABI.json`.

</details>

## Project structure

```
├── Contract.sol         the smart contract
└── src/
    ├── pages/           administrator, institution, student and employer pages
    ├── components/      batch issuing, statistics, LinkedIn sharing
    ├── context/         wallet connection
    └── utils/           contract access, certificate template, PDF export
```

## Team

Built by [Fida Ghourabi](https://github.com/fida-ghourabi), [Yassine Mathlouthi](https://github.com/yassine-mathlouthi) and [Mohamed Said Chbinou](https://github.com/DivineSpeed).
