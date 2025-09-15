# 📢 Post Your Token to the Static List (fdv.lol)

If you want your token included in the **static token list** on [fdv.lol](https://fdv.lol), you only need to edit the `mints.json` file.  
This is a simplified process for projects that don’t require ads or rotating slots.

---

## 🛠️ Step 1 — Clone the Repo

First, fork or clone the **fdv.lol** repository:

```bash
git clone https://github.com/builders-toronto/fdv.lol.git
cd fdv.lol
```

---

## 📍 Step 2 — Add Your Mint to the Static List

Open [mints.json](https://github.com/builders-toronto/fdv.lol/blob/main/tools/static/mints.json?utm_source=chatgpt.com) and add your token’s mint address.  

Example format:

```json
[
  "BrEiwuaLCuG7nG9bMuDg9ihp6sisvD6DCqNjrudHxmzg",
  "HBoNJ5v8g71s2boRivrHnfSB5MVPLDHHyVjruPfhGkvL"
]
```

- Just add your mint address as a new line in the array.  
- Ensure your entry is a **valid Solana mint address** in quotes.  
- Keep the JSON valid — don’t forget commas between entries!

---

## 📤 Step 3 — Submit a Pull Request

Commit your changes:

```bash
git checkout -b add-your-token-static
git commit -am "Add [YOUR TOKEN MINT] to mints.json"
git push origin add-your-token-static
```

Open a Pull Request against **main** on GitHub.  
Our team will review and approve if your entry is valid.

---

## 💡 Tips for Acceptance

- ✅ Provide a valid **Solana mint address** only.  
- ✅ Make sure the JSON remains properly formatted.  
- ❌ Do **not** include ads or metadata — this guide is **static list only**.  

---

## 💬 Need Help?

If you run into issues, join the conversation in the [Giscus discussion board](https://github.com/builders-toronto/fdv.lol/discussions).  
The community and devs are happy to assist.