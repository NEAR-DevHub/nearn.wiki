<html>
<body>
<!--StartFragment--><html><head></head><body><p>Absolutely! For a <strong>GitHub Wiki / Issue</strong>, we want it <strong>clean, readable, and scannable</strong> with clear headings, tables, and bullet points. Here's a polished version optimized for GitHub Wiki display:</p>
<hr>
<h1>📄 Talent (Contributor) – Profile Creation Flow</h1>
<h2>🎯 Main User Story</h2>
<p><strong>As a Talent (Contributor), I want to complete my profile by providing my identity, wallet, skills, location, and social links, so that the NEARN platform can:</strong></p>
<ul>
<li>
<p>Personalize my experience</p>
</li>
<li>
<p>Ensure I am eligible for rewards</p>
</li>
<li>
<p>Make me discoverable to Sponsors and other Talents</p>
</li>
</ul>
<hr>
<h2>📋 Required Fields</h2>

Field | Requirement
-- | --
Profile Picture | Mandatory – must upload a picture
Full Name | Mandatory – text input
Username | Mandatory – unique value
Location | Mandatory – text input or suggested autocomplete
NEAR Wallet | Mandatory – valid NEAR wallet address
Skills | Mandatory – at least one selected
Socials | Mandatory – at least one valid social link


<hr>
<h2>✅ Acceptance Criteria</h2>
<h3>1️⃣ Profile Picture</h3>
<ul>
<li>
<p><strong>Given</strong> the Talent is on the profile creation screen<br>
<strong>When</strong> they upload a profile picture<br>
<strong>Then</strong> it is stored and displayed in the profile</p>
</li>
<li>
<p><strong>Given</strong> the Talent does not upload a profile picture<br>
<strong>When</strong> they try to save the profile<br>
<strong>Then</strong> the system prevents saving and shows a validation message</p>
</li>
</ul>
<hr>
<h3>2️⃣ Full Name</h3>
<ul>
<li>
<p><strong>Given</strong> the Talent enters a full name<br>
<strong>When</strong> they save the profile<br>
<strong>Then</strong> the full name is stored and displayed</p>
</li>
<li>
<p><strong>Given</strong> the Talent leaves the full name empty<br>
<strong>When</strong> they try to save<br>
<strong>Then</strong> the system prevents saving and shows a validation message</p>
</li>
</ul>
<hr>
<h3>3️⃣ Username</h3>
<ul>
<li>
<p><strong>Given</strong> the Talent enters a unique username<br>
<strong>When</strong> they save the profile<br>
<strong>Then</strong> the username is stored and displayed</p>
</li>
<li>
<p><strong>Given</strong> the Talent tries to use an already taken username<br>
<strong>When</strong> they save<br>
<strong>Then</strong> the system prevents saving and requires a unique username</p>
</li>
<li>
<p><strong>Given</strong> the Talent leaves the username empty<br>
<strong>When</strong> they save<br>
<strong>Then</strong> the system prevents saving and shows a validation message</p>
</li>
</ul>
<hr>
<h3>4️⃣ Location</h3>
<ul>
<li>
<p><strong>Given</strong> the Talent enters a location<br>
<strong>When</strong> they save the profile<br>
<strong>Then</strong> the location is stored and displayed</p>
</li>
<li>
<p><strong>Given</strong> the Talent leaves the location empty<br>
<strong>When</strong> they try to save<br>
<strong>Then</strong> the system prevents saving and shows a validation message</p>
</li>
</ul>
<hr>
<h3>5️⃣ NEAR Wallet Address</h3>
<ul>
<li>
<p><strong>Given</strong> the Talent enters a valid NEAR wallet address<br>
<strong>When</strong> they save the profile<br>
<strong>Then</strong> the wallet is validated and stored</p>
</li>
<li>
<p><strong>Given</strong> the Talent enters an invalid wallet address<br>
<strong>When</strong> they try to save<br>
<strong>Then</strong> the system prevents saving and shows an error message</p>
</li>
<li>
<p><strong>Given</strong> the Talent leaves the wallet empty<br>
<strong>When</strong> they try to save<br>
<strong>Then</strong> the system prevents saving and shows a validation message</p>
</li>
</ul>
<hr>
<h3>6️⃣ Skills</h3>
<ul>
<li>
<p><strong>Given</strong> the Talent selects at least one skill<br>
<strong>When</strong> they save the profile<br>
<strong>Then</strong> the selected skills are stored and displayed</p>
</li>
<li>
<p><strong>Given</strong> the Talent selects no skills<br>
<strong>When</strong> they try to save<br>
<strong>Then</strong> the system prevents saving and shows a validation message</p>
</li>
</ul>
<blockquote>
<p>Reference: <a href="https://github.com/NEAR-DevHub/nearn/wiki/Skills-List">Skills List</a></p>
</blockquote>
<hr>
<h3>7️⃣ Socials</h3>
<ul>
<li>
<p><strong>Given</strong> the Talent adds at least one valid social link<br>
<strong>When</strong> they save the profile<br>
<strong>Then</strong> the social link is stored and displayed</p>
</li>
<li>
<p><strong>Given</strong> the Talent enters an invalid social link<br>
<strong>When</strong> they try to save<br>
<strong>Then</strong> the system prevents saving and shows a validation message</p>
</li>
<li>
<p><strong>Given</strong> the Talent leaves all social links empty<br>
<strong>When</strong> they try to save<br>
<strong>Then</strong> the system prevents saving and requires at least one link</p>
</li>
</ul>
<hr>
<h3>8️⃣ ✅ Create Profile (Final Completion)</h3>
<ul>
<li>
<p><strong>Given</strong> the Talent has filled all required fields (Profile Picture, Full Name, Username, Location, Wallet, at least one Skill, at least one Social link)<br>
<strong>When</strong> they click <strong>“Create Profile”</strong><br>
<strong>Then</strong> the system saves the profile successfully and assigns the <strong>Talent role</strong></p>
</li>
<li>
<p><strong>Given</strong> the Talent leaves at least one required field empty or invalid<br>
<strong>When</strong> they click <strong>“Create Profile”</strong><br>
<strong>Then</strong> the system prevents profile creation and shows specific validation errors</p>
</li>
</ul>
<hr>
<p>This format is <strong>GitHub Wiki-ready</strong>, fully Markdown-compatible, visually structured, and easy to scan.</p>
<p>If you want, I can also <strong>add collapsible sections</strong> for each field so the wiki page stays compact but expandable. This is great if you have lots of acceptance criteria.</p>
<p>Do you want me to do that?</p></body></html><!--EndFragment-->
</body>
</html>Absolutely! For a **GitHub Wiki / Issue**, we want it **clean, readable, and scannable** with clear headings, tables, and bullet points. Here's a polished version optimized for GitHub Wiki display:

---

# 📄 Talent (Contributor) – Profile Creation Flow

## 🎯 Main User Story

**As a Talent (Contributor), I want to complete my profile by providing my identity, wallet, skills, location, and social links, so that the NEARN platform can:**

* Personalize my experience
* Ensure I am eligible for rewards
* Make me discoverable to Sponsors and other Talents

---

## 📋 Required Fields

| Field           | Requirement                                          |
| --------------- | ---------------------------------------------------- |
| Profile Picture | **Mandatory** – must upload a picture                |
| Full Name       | **Mandatory** – text input                           |
| Username        | **Mandatory** – unique value                         |
| Location        | **Mandatory** – text input or suggested autocomplete |
| NEAR Wallet     | **Mandatory** – valid NEAR wallet address            |
| Skills          | **Mandatory** – at least one selected                |
| Socials         | **Mandatory** – at least one valid social link       |

---

## ✅ Acceptance Criteria

### 1️⃣ Profile Picture

* **Given** the Talent is on the profile creation screen
  **When** they upload a profile picture
  **Then** it is stored and displayed in the profile

* **Given** the Talent does not upload a profile picture
  **When** they try to save the profile
  **Then** the system prevents saving and shows a validation message

---

### 2️⃣ Full Name

* **Given** the Talent enters a full name
  **When** they save the profile
  **Then** the full name is stored and displayed

* **Given** the Talent leaves the full name empty
  **When** they try to save
  **Then** the system prevents saving and shows a validation message

---

### 3️⃣ Username

* **Given** the Talent enters a unique username
  **When** they save the profile
  **Then** the username is stored and displayed

* **Given** the Talent tries to use an already taken username
  **When** they save
  **Then** the system prevents saving and requires a unique username

* **Given** the Talent leaves the username empty
  **When** they save
  **Then** the system prevents saving and shows a validation message

---

### 4️⃣ Location

* **Given** the Talent enters a location
  **When** they save the profile
  **Then** the location is stored and displayed

* **Given** the Talent leaves the location empty
  **When** they try to save
  **Then** the system prevents saving and shows a validation message

---

### 5️⃣ NEAR Wallet Address

* **Given** the Talent enters a valid NEAR wallet address
  **When** they save the profile
  **Then** the wallet is validated and stored

* **Given** the Talent enters an invalid wallet address
  **When** they try to save
  **Then** the system prevents saving and shows an error message

* **Given** the Talent leaves the wallet empty
  **When** they try to save
  **Then** the system prevents saving and shows a validation message

---

### 6️⃣ Skills

* **Given** the Talent selects at least one skill
  **When** they save the profile
  **Then** the selected skills are stored and displayed

* **Given** the Talent selects no skills
  **When** they try to save
  **Then** the system prevents saving and shows a validation message

> Reference: [[Skills List](https://github.com/NEAR-DevHub/nearn/wiki/Skills-List)](https://github.com/NEAR-DevHub/nearn/wiki/Skills-List)

---

### 7️⃣ Socials

* **Given** the Talent adds at least one valid social link
  **When** they save the profile
  **Then** the social link is stored and displayed

* **Given** the Talent enters an invalid social link
  **When** they try to save
  **Then** the system prevents saving and shows a validation message

* **Given** the Talent leaves all social links empty
  **When** they try to save
  **Then** the system prevents saving and requires at least one link

---

### 8️⃣ ✅ Create Profile (Final Completion)

* **Given** the Talent has filled all required fields (Profile Picture, Full Name, Username, Location, Wallet, at least one Skill, at least one Social link)
  **When** they click **“Create Profile”**
  **Then** the system saves the profile successfully and assigns the **Talent role**

* **Given** the Talent leaves at least one required field empty or invalid
  **When** they click **“Create Profile”**
  **Then** the system prevents profile creation and shows specific validation errors

---

