# Network Configs (nmtui)

<img width="466" height="372" alt="image" src="https://github.com/user-attachments/assets/85e99ed8-b0ab-4a27-a50a-1e5ebfc9eab5" />


---

### Hostname

<img width="410" height="187" alt="image" src="https://github.com/user-attachments/assets/23af0842-529e-4f14-b0a3-78bfbf79f3a4" />

---

### User & Group Creation

<img width="376" height="76" alt="image" src="https://github.com/user-attachments/assets/fcbe5e3f-e181-45e9-9ed9-ec385f3c1f06" />

<img width="322" height="28" alt="image" src="https://github.com/user-attachments/assets/39602064-fcb3-42b3-ad12-8908249e815f" />

---

### Domain Joining

installation:


<img width="629" height="20" alt="image" src="https://github.com/user-attachments/assets/bbc6a4f7-0112-4dea-9593-0bfe5e73158e" />

Joining AD


<img width="515" height="15" alt="image" src="https://github.com/user-attachments/assets/60432fdb-7792-41d1-9ef8-37c8a71edf9e" />


<img width="430" height="17" alt="image" src="https://github.com/user-attachments/assets/c551f97c-baa7-44b3-8652-965890d2df46" />

Realm list

<img width="344" height="208" alt="image" src="https://github.com/user-attachments/assets/f4ccc367-aa05-47a8-89b4-0a3feb3ed5b6" />



---

### Firewall & Apache


<img width="952" height="352" alt="image" src="https://github.com/user-attachments/assets/8d4b348d-41ef-439e-b2f3-f5c5bf565756" />

<img width="799" height="33" alt="image" src="https://github.com/user-attachments/assets/55817bfb-4de7-49cb-834d-2f74237c4e66" />

<img width="436" height="33" alt="image" src="https://github.com/user-attachments/assets/23165df4-919d-4d5c-bde6-5c1052dcd246" />


---

# Installing php and openssl

<img width="1146" height="16" alt="image" src="https://github.com/user-attachments/assets/3998cc36-81c8-4137-8075-3652ac51b40b" />

<img width="436" height="17" alt="image" src="https://github.com/user-attachments/assets/468a199c-296f-4a86-8f22-88a26dbf904b" />

<img width="918" height="68" alt="image" src="https://github.com/user-attachments/assets/8af62c81-daf3-411f-8c67-b5a282d73c39" />


---

# CSR creation

<img width="378" height="17" alt="image" src="https://github.com/user-attachments/assets/5032e5db-ad25-4206-9c81-a6c77b6cffa0" />

```text
Create a grav.cnf file
```

<img width="446" height="228" alt="image" src="https://github.com/user-attachments/assets/41a37f52-e239-4b3e-85ec-1256a3ea9ea2" />

<img width="999" height="76" alt="image" src="https://github.com/user-attachments/assets/b782b81b-c4d9-4ae8-92e1-a459b6600d9a" />

<img width="692" height="19" alt="image" src="https://github.com/user-attachments/assets/36bca815-d043-497d-8e8a-9db1bac9c5a2" />


<img width="498" height="224" alt="image" src="https://github.com/user-attachments/assets/e0fbc200-d698-4129-b35e-f587d0aed13f" />
---

### SSH service

enable sshd

```text
sudo systemctl enable --now sshd
```

note. The reason for this to allow the Windows server to remotely access the cert request.

---

### Installing cert files

<img width="591" height="180" alt="image" src="https://github.com/user-attachments/assets/7c847d8c-f9c5-4ce4-bb2a-3998fa666fa3" />

```
Comparing md5 hash to ensure no changes
```
<img width="504" height="140" alt="image" src="https://github.com/user-attachments/assets/6ad1f981-92ae-4fa3-9e26-d9472b7d5fae" />

---

### Installing Grav

```text
Doing this in Powershell from Winsrv to Rocky (SCP)
```

<img width="626" height="151" alt="image" src="https://github.com/user-attachments/assets/1cf554e6-cde8-496c-83d7-3b70a0b00b28" />

<img width="733" height="46" alt="image" src="https://github.com/user-attachments/assets/961b3cd7-8a81-486b-9b26-989886600abf" />

```bash
sudo unzip grav-admin.zip -d /var/www/ | sudo mv /var/www/grav-admin /var/www/grav
```

```bash
sudo chown -R apache:apache /var/www/grav | sudo semanage fcontext -a -t | httpd_sys_rw_content_t "/var/www/grav(/.*)?" | sudo restorecon -Rv /var/www/grav
```

<img width="445" height="184" alt="image" src="https://github.com/user-attachments/assets/28f9764c-f337-4355-9f1e-6f26bdebb264" />

```bash
/etc/httpd/conf.d/grav.conf
```

```bash
sudo chmod 640 /etc/httpd/conf.d/grav.conf
sudo systemctl restart httpd
```

---

### disable webtestpage

<img width="969" height="57" alt="image" src="https://github.com/user-attachments/assets/d4376452-702e-43c6-b034-3e894b6d73c1" />
