<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📄 Talent (Contributor) – Profile Creation Flow</h1>
<h2>🎯 Main User Story</h2>
<p><strong>As a Talent (Contributor), I want to complete my profile by providing my identity, wallet, skills, location, and social links, so that the NEARN platform can personalize my experience, ensure I am eligible for rewards, and make me discoverable to Sponsors and other Talents.</strong></p>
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
<h3>Profile Picture</h3>
<ul>
<li>
<p><strong>Given</strong> the Talent is on the profile creation screen,<br>
<strong>When</strong> he uploads a profile picture,<br>
<strong>Then</strong> the image is stored and displayed in the profile.</p>
</li>
<li>
<p><strong>Given</strong> the Talent does not upload a profile picture,<br>
<strong>When</strong> he tries to save the profile,<br>
<strong>Then</strong> the system prevents saving and shows a validation message.</p>
</li>
</ul>
<hr>
<h3>Full Name</h3>
<ul>
<li>
<p><strong>Given</strong> the Talent enters a full name,<br>
<strong>When</strong> he saves the profile,<br>
<strong>Then</strong> the full name is stored and displayed.</p>
</li>
<li>
<p><strong>Given</strong> the Talent leaves the full name field empty,<br>
<strong>When</strong> he tries to save,<br>
<strong>Then</strong> the system prevents saving and shows a validation message.</p>
</li>
</ul>
<hr>
<h3>Username</h3>
<ul>
<li>
<p><strong>Given</strong> the Talent enters a unique username,<br>
<strong>When</strong> he saves the profile,<br>
<strong>Then</strong> the username is stored and displayed.</p>
</li>
<li>
<p><strong>Given</strong> the Talent tries to use an already taken username,<br>
<strong>When</strong> he tries to save,<br>
<strong>Then</strong> the system prevents saving and requires a unique username.</p>
</li>
<li>
<p><strong>Given</strong> the Talent leaves the username empty,<br>
<strong>When</strong> he tries to save,<br>
<strong>Then</strong> the system prevents saving and shows a validation message.</p>
</li>
</ul>
<hr>
<h3>Location</h3>
<ul>
<li>
<p><strong>Given</strong> the Talent enters a location,<br>
<strong>When</strong> he saves the profile,<br>
<strong>Then</strong> the location is stored and displayed.</p>
</li>
<li>
<p><strong>Given</strong> the Talent leaves the location field empty,<br>
<strong>When</strong> he tries to save,<br>
<strong>Then</strong> the system prevents saving and shows a validation message.</p>
</li>
</ul>
<hr>
<h3>NEAR Wallet Address</h3>
<ul>
<li>
<p><strong>Given</strong> the Talent enters a valid NEAR wallet address,<br>
<strong>When</strong> he saves the profile,<br>
<strong>Then</strong> the wallet is validated and stored.</p>
</li>
<li>
<p><strong>Given</strong> the Talent enters an invalid wallet address,<br>
<strong>When</strong> he tries to save,<br>
<strong>Then</strong> the system prevents saving and shows an error message.</p>
</li>
<li>
<p><strong>Given</strong> the Talent leaves the wallet field empty,<br>
<strong>When</strong> he tries to save,<br>
<strong>Then</strong> the system prevents saving and shows a validation message.</p>
</li>
</ul>
<hr>
<h3>Skills</h3>
[Skills Reference](https://github.com/NEAR-DevHub/nearn/wiki/Skills-List)
[Skills Reference](https://github.com/NEAR-DevHub/nearn/wiki/Skills-List)
<ul>
<li>
<p><strong>Given</strong> the Talent selects at least one skill,<br>
<strong>When</strong> he saves the profile,<br>
<strong>Then</strong> the selected skills are stored and displayed.</p>
</li>
<li>
<p><strong>Given</strong> the Talent selects no skills,<br>
<strong>When</strong> he tries to save,<br>
<strong>Then</strong> the system prevents saving and shows a validation message.</p>
</li>
</ul>
<hr>
<h3>Socials</h3>
<ul>
<li>
<p><strong>Given</strong> the Talent adds at least one valid social link,<br>
<strong>When</strong> he saves the profile,<br>
<strong>Then</strong> the social link is stored and displayed.</p>
</li>
<li>
<p><strong>Given</strong> the Talent enters an invalid social link,<br>
<strong>When</strong> he tries to save,<br>
<strong>Then</strong> the system prevents saving and shows a validation message.</p>
</li>
<li>
<p><strong>Given</strong> the Talent leaves all social links empty,<br>
<strong>When</strong> he tries to save,<br>
<strong>Then</strong> the system prevents saving and requires at least one link.</p>
</li>
</ul>
<hr>
<h3>✅ Create Profile (Final Completion)</h3>
<ul>
<li>
<p><strong>Given</strong> the Talent has filled in all required fields (Profile Picture, Full Name, Username, Location, Wallet, at least one Skill, at least one Social link),<br>
<strong>When</strong> he clicks on “Create Profile,”<br>
<strong>Then</strong> the system saves the profile successfully and assigns the <strong>Talent role</strong> to the user.</p>
</li>
<li>
<p><strong>Given</strong> the Talent leaves at least one required field empty or invalid,<br>
<strong>When</strong> he clicks on “Create Profile,”<br>
<strong>Then</strong> the system prevents profile creation and shows specific validation errors for missing/invalid fields.</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>