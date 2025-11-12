This project is a decentralized application (DApp) built on the Ethereum blockchain that allows users to securely register, verify, and manage documents without storing the actual document data on-chain.
Instead, the system stores cryptographic hashes of documents, ensuring privacy, authenticity, and immutability.

 Key Features:

Document Registration:
Users upload a document, whose SHA-256 hash is computed locally (off-chain) and stored on the blockchain along with a secret key hash and description.

Zero-Knowledge Proof (ZKP)-Inspired Verification:
Verification is done by providing a secret key. The smart contract compares the hashed version of the provided key with the stored secret key hash — proving ownership or knowledge without revealing the actual secret.

Tamper-Proof Records:
Once a document hash is registered, it cannot be altered or replaced, ensuring document integrity and authenticity.

Complete Decentralization:
All records are stored on the Ethereum blockchain. No centralized authority or database is required.


 How to Run the Project
 Requirements

•	Make sure you have these installed:
•	Node.js & npm → https://nodejs.org
•	MetaMask browser extension → https://metamask.io
•	Remix IDE → https://remix.ethereum.org
•	(Optional): VS Code or any text editor for frontend code

 Step 1: Compile & Deploy the Smart Contract

i.	Go to  Remix IDE
ii.	Create a new file named verification.sol
iii.	Paste your smart contract code into it
iv.	In the Solidity Compiler tab:
v.	Select compiler version (e.g., 0.8.0 or higher)
vi.	Click Compile verification.sol
vii.	Go to the Deploy & Run Transactions tab:
viii.	Set Environment → Injected Provider – MetaMask
ix.	Connect MetaMask (it will use your test network, e.g., Sepolia, Goerli, or Ganache)
x.	Click Deploy

 Once deployed, you’ll see a contract address — copy it!
This is what your frontend (index.html) will use to interact with the blockchain.

 Step 2: Set Up the Frontend (index.html)
i.	Open your project folder in VS Code or any editor
ii.	In your index.html, locate the part where the contract address and ABI are defined — replace them with:
iii.	const contractAddress = "YOUR_DEPLOYED_CONTRACT_ADDRESS";
iv.	const contractABI = [ /* paste your contract ABI here */ ];
v.	 You can get the ABI from Remix → Compilation Details → “ABI” → Copy
vi.	Save the file.

 Step 3: Run the Web App
Step 4: Connect MetaMask
i.	Open the web page (index.html or localhost)
ii.	Click “Connect Wallet” (it will open MetaMask)
iii.	Select your test network (Sepolia / Goerli)
iv.	Approve the connection

Step 5: Test the DApp
 To Register a Document:
1.	Choose a document file
2.	Enter a secret key and description
3.	Click “Upload Document”
→ MetaMask will ask for confirmation
→ Approve transaction
→ The document hash and secret key hash are stored on the blockchain
 To Verify:
1.	Upload the same document
2.	Enter the same secret key
3.	Click “Verify Document”
→ Contract checks hash match
→ Shows “Verified” or “Invalid” message

