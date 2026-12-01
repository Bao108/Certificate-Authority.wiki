# Network Configs

<img width="545" height="533" alt="image" src="https://github.com/user-attachments/assets/2ffc9d6d-bcab-42a2-9cd6-62bc97060f95" />

---

```text
After Domain Creation
```

<img width="359" height="326" alt="image" src="https://github.com/user-attachments/assets/3d015573-80ee-4ba9-b7ba-b67e4419624f" />


...

---
# Installing Active Directory


<img width="1022" height="124" alt="image" src="https://github.com/user-attachments/assets/0d009fb6-3acc-4d8f-8e85-40345144d89d" />

<img width="606" height="286" alt="image" src="https://github.com/user-attachments/assets/e2c3e7e1-4360-4c6a-a07c-7c9e2c5eaac7" />

<img width="594" height="232" alt="image" src="https://github.com/user-attachments/assets/4c460c5d-2971-4eb3-99d1-08665e6f3f7e" />


<img width="457" height="239" alt="image" src="https://github.com/user-attachments/assets/8284a086-ec5d-466b-a2e8-d1270f3877ec" />

<img width="983" height="515" alt="image" src="https://github.com/user-attachments/assets/a1012f7d-81fe-4559-b3c4-7bf81676b8d0" />


<img width="334" height="298" alt="image" src="https://github.com/user-attachments/assets/706379b3-29fc-4711-b66a-fe7655cf6569" />



<img width="661" height="288" alt="image" src="https://github.com/user-attachments/assets/da439e1c-da64-4cb5-9880-1d021ab7f8a5" />

---

# User creation & Groups

<img width="889" height="458" alt="image" src="https://github.com/user-attachments/assets/b83689da-9aa1-47a8-a1d1-27b680ed5fb2" />

<img width="786" height="329" alt="image" src="https://github.com/user-attachments/assets/cb71b76e-562f-4d99-b17c-2e0bd988fa86" />

---

# DNS

### PTR (Forward & Reverse lookup Zones)


### Forward
<img width="667" height="300" alt="image" src="https://github.com/user-attachments/assets/4a84e1f4-9fc2-4463-b849-38282792af3a" />



### Reverse
<img width="576" height="372" alt="image" src="https://github.com/user-attachments/assets/c5022b21-74c2-4c39-a87b-e0f491c829de" />

### adding PTR Reverse
<img width="308" height="202" alt="image" src="https://github.com/user-attachments/assets/28c94f77-65f6-4021-a6e3-0d82497139a5" />




---
# Certificate Authority

Installation:


<img width="542" height="286" alt="image" src="https://github.com/user-attachments/assets/9af11dd2-ad8d-4c6d-94ee-f650623184ca" />
---

<img width="431" height="262" alt="image" src="https://github.com/user-attachments/assets/8aee8de5-2333-498e-a38f-703023a1f0f6" />

---

<img width="602" height="363" alt="image" src="https://github.com/user-attachments/assets/52db1cd5-72c8-4269-bf5a-79a56af6f4fb" />


---

### IIS

<img width="855" height="515" alt="image" src="https://github.com/user-attachments/assets/bc77567f-137d-419d-9384-d8563413789a" />

Sites → Default Web Site → Bindings → Add. Choose type https, port 443, and the certificate made.

---

### Testing certsrv web

<img width="1159" height="342" alt="image" src="https://github.com/user-attachments/assets/f3d7e9ea-161a-4860-8bb3-098f615d4821" />


---

### certsrv

<img width="673" height="290" alt="image" src="https://github.com/user-attachments/assets/deb50062-bfca-4f2d-8a6c-6e92f3311c5c" />


### Accepting CSR


<img width="807" height="292" alt="image" src="https://github.com/user-attachments/assets/6f413bb7-7998-4fd5-9fae-f66920868890" />


```text
Request a certificate.
advanced certificate request.
Paste the CSR into the Saved Request box.
In Certificate Template, choose Web Server.
```

<img width="651" height="128" alt="image" src="https://github.com/user-attachments/assets/83453715-caed-4e26-b5f0-3347da872d53" />

<img width="560" height="67" alt="image" src="https://github.com/user-attachments/assets/7e4a5ca0-9d46-45ec-b6c6-54734600c091" />


```text
Copying cert from rocky linux using secure copy (scp)

stynax:

cd $Home\Desktop
scp web1-ea@192.168.1.109:/home/web1-ea/grav-cert/grav.csr

```

<img width="733" height="53" alt="image" src="https://github.com/user-attachments/assets/cfaf1849-286d-4c85-9f45-067782c7b4aa" />


```text
Find the csr in this pc from ea user paste cert key and select Base 64 encoded then DOWNLOAD
```

<img width="388" height="116" alt="image" src="https://github.com/user-attachments/assets/fc1f4e6b-2e0a-4e5d-9516-82e528563017" />

---

### Download CA, cert chain or CRL

<img width="964" height="253" alt="image" src="https://github.com/user-attachments/assets/4e0818ac-280b-4a62-b030-89948afe878c" />

<img width="704" height="352" alt="image" src="https://github.com/user-attachments/assets/4691ca00-0605-4d66-85d1-7ed017c0f540" />

---

### Send Rocky the certnew files

<img width="727" height="47" alt="image" src="https://github.com/user-attachments/assets/75bbaf87-b38e-4bc2-bc0e-ffe9a0afbc6a" />


<img width="733" height="175" alt="image" src="https://github.com/user-attachments/assets/b8141728-c4e5-4ba6-9101-a3211475a876" />

<img width="722" height="40" alt="image" src="https://github.com/user-attachments/assets/38429405-801f-492c-b1db-d16fd0aad57e" />

---

### Install Grav (Don't unzip and select admin plug2)

---

### Testpage

<img width="742" height="434" alt="image" src="https://github.com/user-attachments/assets/af6975ac-1441-42a8-a0d5-f79e823f666f" />

----

### Microsoft Business

<img width="717" height="358" alt="image" src="https://github.com/user-attachments/assets/b723e150-52fc-4539-84c9-aada6e68cf3b" />

```text
Download the key so it can be added to the administrative template 

extract the file in desktop direectory

```

### Registry Editor  & GPO

<img width="514" height="253" alt="image" src="https://github.com/user-attachments/assets/f1cb64d9-98ab-49b1-a952-2b42baa68891" />

<img width="309" height="351" alt="image" src="https://github.com/user-attachments/assets/26163b28-c098-4f8b-996e-ed0b50212070" />

### Scope

<img width="723" height="341" alt="image" src="https://github.com/user-attachments/assets/393cc88f-f5e8-45d2-8288-c48622304b23" />


### Delegation

<img width="558" height="333" alt="image" src="https://github.com/user-attachments/assets/02c62f4e-4422-46d7-aaa1-133022988005" />

```text
Only given R permissions 
```

### Link GPO to domain (ea.local)

<img width="715" height="359" alt="image" src="https://github.com/user-attachments/assets/511f809e-60d6-443f-baa7-29b5cef6c985" />



---

### GPO 

```text
Block James and kat in the Grav-Block group
```
<img width="695" height="440" alt="image" src="https://github.com/user-attachments/assets/d80fdf9f-9840-4ba8-9d77-a3063da80c46" />

---



