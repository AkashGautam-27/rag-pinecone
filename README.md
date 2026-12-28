# RAG Project — Step-by-Step Theory Explanation

Ye ek **RAG (Retrieval-Augmented Generation)** project hai jo company policy PDF se sawaalon ka sahi aur factual jawab deta hai. Neeche poora flow bina code ke, theory me step-by-step samjhaya gaya hai.

---

## RAG Kya Hota Hai?

Normally ek LLM sirf apni training data ke basis par jawab deta hai. Use aapki private PDF ya company policy ke baare me pata nahi hota.

**RAG** is problem ko solve karta hai:
- Pehle aapke document (PDF) ko searchable memory (Vector Database) me store kiya jata hai.
- Jab user koi sawaal poochta hai, to pehle us memory se sirf **relevant hissa (context)** nikala jata hai.
- Phir wo context aur user ka sawaal dono LLM ko diye jate hain, taaki LLM sirf usi data ke basis par accurate jawab de.

---

## Overall Flow

```mermaid
flowchart TD
    A["1. LLM Setup (LangChain + Groq)"] --> B["2. Vector DB & Embeddings Setup (Pinecone)"]
    B --> C["3. Index Creation (One-time)"]
    C --> D["4. Data Ingestion (PDF → Chunks → Vectors → Pinecone)"]
    D --> E["5. Ask / Query (Question → Similarity Search → Context → LLM → Answer)"]
```

---

## Step 1: LLM ko LangChain se Implement Karna (`server/src/llm.js`)

Sabse pehle ek Large Language Model (LLM) ko project se connect kiya gaya hai.
- **LangChain** ka use karke **Groq** ke LLM (`openai/gpt-oss-120b`) ko integrate kiya gaya hai.
- **Temperature ko `0`** rakha gaya hai taaki model creative ya random jawab na de, balki factual aur consistent jawab de.
- **Environment variables (`.env`)** ke through API key securely load ki jati hai.
- Ek simple function banaya gaya hai jo koi bhi prompt leta hai aur LLM ka reply wapas deta hai.

---

## Step 2: Vector Database aur Embeddings Setup (`server/src/pinecone.js`)

Ab hume aisa system chahiye jo text ka **matlab (meaning)** samajh kar use store aur search kar sake.
- **Embeddings:** Text ko numbers ki list (vectors) me convert karne ki process ko embeddings kehte hain. Is project me Pinecone ka `multilingual-e5-large` embedding model use kiya gaya hai.
- **Vector Database (Pinecone):** Ye ek special database hai jo in vectors ko store karta hai aur similar meaning wale text ko bahut fast dhoondh leta hai.
- **Namespace:** Ek hi index ke andar data ko alag-alag categories me rakhne ke liye `grocery-policy` naam ka namespace use kiya gaya hai.

---

## Step 3: Pinecone Index Banana (`server/src/createIndex.js`)

Data store karne se pehle Pinecone par ek **Index** (container/table ki tarah) banana padta hai.
- Is index ka naam `company-policy` rakha gaya hai.
- **Dimension (`1024`):** Ye embedding model ke vector size se match karta hai.
- **Metric (`cosine`):** Do vectors ke beech kitni similarity hai, ye measure karne ka tarika.
- **Serverless Spec:** AWS `us-east-1` region par serverless mode me index banaya gaya hai.
- Ye step **sirf ek baar** run karna hota hai.

---

## Step 4: Data Ingestion (`server/src/ingest.js`)

Ye wo step hai jisme aapki PDF ko Vector Database me daala jata hai:
1. **PDF Load Karna:** `data/company_policy.pdf` file ko read kiya jata hai.
2. **Chunking (Chhote Hisso me Todna):** Poori PDF ko ek saath LLM ya database ko dena sahi nahi hota, isliye use chhote-chhote chunks me toda jata hai.
   - **Chunk Size:** Har chunk lagbhag `500` characters ka hota hai.
   - **Chunk Overlap:** Har agle chunk me pichle chunk ka `100` characters repeat hota hai taaki beech ka context ya sentence ka matlab na toote.
3. **Embedding Generation:** Har chunk ko embedding model ke through vector me convert kiya jata hai.
4. **Vector DB me Store Karna:** Saare chunks aur unke vectors ko Pinecone index ke `grocery-policy` namespace me save kar diya jata hai.

---

## Step 5: Sawaal Poochna aur Jawab Lana (`server/src/ask.js`)

Ye main RAG step hai jab user koi sawaal poochta hai:
1. **User ka Question:** Jaise *"What is the policy ID of FreshBasket Grocery?"*
2. **Similarity Search (Retrieval):** Pinecone me search karke question ke sabse kareeb (most similar) **top 3 chunks** nikale jate hain.
3. **Context Banana:** Un 3 chunks ke text ko jod kar ek single `context` taiyar kiya jata hai.
4. **Strict Prompting:** LLM ko ek clear instruction diya jata hai ki:
   - Jawab **sirf diye gaye context** se hi dena hai.
   - Agar jawab context me nahi milta, to seedha *"i don't know"* bol dena hai (hallucination rokne ke liye).
5. **Generation:** Ye prompt Step 1 wale LLM ko bheja jata hai, jo context padh kar final jawab return karta hai.

---

## Short Summary

| Step | File | Role |
|---|---|---|
| 1 | `server/src/llm.js` | LangChain + Groq se LLM connect karna |
| 2 | `server/src/pinecone.js` | Embeddings aur Pinecone database config karna |
| 3 | `server/src/createIndex.js` | Pinecone par `company-policy` index banana (one-time) |
| 4 | `server/src/ingest.js` | PDF load → Chunking → Embeddings → Pinecone me store |
| 5 | `server/src/ask.js` | Question → Top 3 similar chunks → Prompt → LLM Answer |
