# CYBER_JOURNAL // Multi-Page Blog/Portfolio

A complete cyberpunk-themed cybersecurity blog/journal for documenting CTF writeups, homelab projects, study notes, and custom tools.

## 📁 Site Structure

```
cyber-journal-site/
├── index.html                      # Home page with recent activity
├── study-notes.html                # Security concepts & exam prep
├── tools-scripts.html              # Custom utilities & scripts
├── homelab-infrastructure.html     # Hardware & network architecture
├── homelab-projects.html           # Security lab, monitoring, honeypots
└── homelab-automation.html         # Ansible, Docker, CI/CD
```

## 🎨 Design Features

- **Amditis Terminal Theme** - Exact cyberpunk styling with acid/signal/ice colors
- **Fully Responsive** - Works perfectly on mobile and desktop
- **Sidebar Navigation** - Easy access between all sections
- **Syntax Highlighting** - Code blocks with proper coloring
- **Accordion Sections** - Collapsible study notes
- **Interactive Cards** - Hover effects and animations

## 📝 Content Sections

### Home Page (index.html)
- Quick stats dashboard
- Recent activity feed
- Links to all major sections
- Overview of projects and writeups

### Study Notes (study-notes.html)
- **Web Exploitation**: SQL injection, XSS, file uploads
- **Privilege Escalation**: Linux & Windows techniques
- **Active Directory**: Kerberoasting, AS-REP roasting, BloodHound
- Expandable accordion sections with commands and examples

### Tools & Scripts (tools-scripts.html)
- **Reconnaissance**: Auto recon, subdomain finder
- **Exploitation**: Reverse shells, SQLi tester, LFI scanner
- **Automation**: CTF setup, note-taking, wordlist generator
- **Post-Exploitation**: Enumeration, hash extraction
- Full code examples with syntax highlighting

### Homelab Infrastructure (homelab-infrastructure.html)
- **Proxmox Cluster**: 3-node setup with specs
- **Network Architecture**: VLAN segmentation, pfSense, UniFi
- **Storage**: Ceph distributed storage, TrueNAS
- System statistics and health monitoring

### Homelab Projects (homelab-projects.html)
- **Security Lab**: Kali Linux, vulnerable VMs, testing environment
- **Monitoring Stack**: ELK, Prometheus + Grafana
- **Honeypot Network**: T-Pot deployment with statistics
- **Other Projects**: Pi-hole, Vaultwarden, WireGuard, Portainer

### Homelab Automation (homelab-automation.html)
- **Ansible Playbooks**: VM provisioning, system hardening
- **Docker Compose**: Monitoring, ELK, media, security stacks
- **Backup Automation**: Proxmox Backup Server, Restic
- **CI/CD**: Gitea + Drone CI pipelines

## 🚀 Usage

### Quick Start
1. Open `index.html` in any modern browser
2. Navigate using the sidebar menu
3. Click on cards to explore different sections

### Customization
- **Colors**: Edit Tailwind config in each file's `<script>` section
- **Content**: Update text, add your own writeups and projects
- **Images**: Add screenshots by creating an `assets/` folder
- **Links**: Update `href` attributes to point to real writeups

### Hosting Options
- **GitHub Pages**: Upload to repo, enable Pages
- **Netlify/Vercel**: Drag and drop the folder
- **Self-hosted**: Any web server (nginx, Apache)

## 🎯 Perfect For

- Documenting TryHackMe/HackTheBox progress
- Tracking homelab builds and projects
- Creating study notes for security certifications
- Showcasing custom security tools
- Building a professional cybersecurity portfolio

## 🔧 Technologies

- **Tailwind CSS**: Utility-first CSS framework
- **Lucide Icons**: Modern icon library
- **Pure HTML/CSS/JS**: No build process required
- **Responsive Design**: Mobile-first approach

## 📌 Notes

- All pages are standalone HTML files
- No external dependencies except CDN fonts/libraries
- Works offline after first load (CDN caching)
- No database or backend required
- Easy to customize and extend

## 🎨 Color Scheme

```
Void (Background):     #050505
Panel:                 #0a0a0a
Surface:               #111111
Chrome (Text):         #e5e5e5
Acid (Primary):        #ccff00
Signal (Danger):       #ff2a2a
Ice (Secondary):       #00f0ff
```

## 🚀 Next Steps

1. **Add Real Content**: Replace placeholder text with your actual writeups
2. **Create Writeup Pages**: Make individual pages for detailed CTF solutions
3. **Add Screenshots**: Include terminal screenshots and diagrams
4. **Link Projects**: Connect to GitHub repos for your tools
5. **Deploy**: Host on GitHub Pages or your own domain

---

**SYSTEM_STATUS: READY** 🚀

Built with the Amditis cyberpunk terminal aesthetic.
Perfect for documenting your cybersecurity journey!
