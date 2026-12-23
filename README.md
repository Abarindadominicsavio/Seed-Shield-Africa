<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Seed Shield Africa | Indigenous Conservation • Agri-Biotech • Eco-Tourism</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Fraunces -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            forest: {
              DEFAULT: '#2e5a36',
              dark: '#1f3f25',
              light: '#3e7548',
            },
            gold: {
              DEFAULT: '#d4a373',
              dark: '#bc8856',
              light: '#e6c5a3',
            },
            cream: '#faf9f6',
            slateDark: '#2b2d42',
          },
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            serif: ['Fraunces', 'serif'],
          }
        }
      }
    };
  </script>

  <style>
    html {
      scroll-behavior: smooth;
    }
    body {
      background-color: #faf9f6;
      color: #2b2d42;
      font-family: 'Inter', sans-serif;
    }
    /* Admin Edit Mode Visual Cues */
    body.admin-active [data-editable="true"] {
      outline: 2px dashed rgba(212, 163, 115, 0.75);
      outline-offset: 4px;
      border-radius: 6px;
      transition: outline-color 0.2s, background-color 0.2s;
      cursor: text;
    }
    body.admin-active [data-editable="true"]:hover {
      outline-color: #d4a373;
      background-color: rgba(212, 163, 115, 0.08);
    }
    body.admin-active [data-editable="true"]:focus {
      outline: 2px solid #2e5a36;
      background-color: rgba(46, 90, 54, 0.06);
    }

    /* Image Edit Overlay in Admin Mode */
    .editable-img-wrapper {
      position: relative;
    }
    .img-edit-btn {
      display: none;
    }
    body.admin-active .editable-img-wrapper .img-edit-btn {
      display: flex;
    }
    body.admin-active .gallery-delete-btn,
    body.admin-active .news-delete-btn {
      display: flex;
    }
    body.admin-active #add-gallery-card,
    body.admin-active #add-news-card {
      display: flex;
    }

    /* Custom subtle scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #faf9f6;
    }
    ::-webkit-scrollbar-thumb {
      background: #2e5a36;
      border-radius: 4px;
    }
  </style>
</head>
<body class="antialiased selection:bg-gold selection:text-slateDark">

  <!-- ===================================================================== -->
  <!-- ADMIN CONTROL BAR (Visible only when Admin Edit Mode is active)       -->
  <!-- ===================================================================== -->
  <div id="admin-toolbar" class="hidden sticky top-0 z-50 bg-slateDark text-white border-b-4 border-gold shadow-xl px-4 py-3">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <span class="inline-flex items-center justify-center w-8 h-8 rounded-full bg-gold text-slateDark font-bold">
          <i class="fa-solid fa-pen-to-square"></i>
        </span>
        <div>
          <p class="text-sm font-bold text-gold leading-tight">Admin Edit Mode Active</p>
          <p class="text-xs text-gray-300">Click any text to edit inline, or click image buttons to upload photos.</p>
        </div>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <button onclick="openPartnerInboxModal()" class="px-3.5 py-2 bg-white/15 hover:bg-white/25 text-white text-xs sm:text-sm font-semibold rounded-lg shadow transition flex items-center gap-1.5 border border-gold/40">
          <i class="fa-solid fa-inbox text-gold"></i>
          <span>Partner Inbox</span>
          <span id="inbox-unread-badge" class="ml-0.5 px-1.5 py-0.5 text-[11px] font-bold rounded-full bg-gold text-slateDark leading-none">0</span>
        </button>
        <button onclick="saveToLocalStorage()" class="px-3.5 py-2 bg-forest hover:bg-forest-light text-white text-xs sm:text-sm font-semibold rounded-lg shadow transition flex items-center gap-1.5">
          <i class="fa-solid fa-floppy-disk"></i> Save in Browser
        </button>
        <button onclick="exportStandaloneHTML()" class="px-3.5 py-2 bg-gold hover:bg-gold-dark text-slateDark text-xs sm:text-sm font-bold rounded-lg shadow transition flex items-center gap-1.5" title="Download an updated index.html file with all your edits baked in">
          <i class="fa-solid fa-file-export"></i> Download Updated index.html
        </button>
        <button onclick="openPinSettingsModal()" class="px-3 py-2 bg-gray-700 hover:bg-gray-600 text-gray-200 text-xs sm:text-sm font-medium rounded-lg transition flex items-center gap-1.5">
          <i class="fa-solid fa-key"></i> PIN
        </button>
        <button onclick="openConfirmResetModal()" class="px-3 py-2 bg-red-900/80 hover:bg-red-800 text-red-100 text-xs sm:text-sm font-medium rounded-lg transition flex items-center gap-1.5">
          <i class="fa-solid fa-rotate-left"></i> Reset
        </button>
        <button onclick="exitAdminMode()" class="px-3.5 py-2 bg-white/15 hover:bg-white/25 text-white text-xs sm:text-sm font-semibold rounded-lg transition flex items-center gap-1.5">
          <i class="fa-solid fa-right-from-bracket"></i> Exit Admin
        </button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- NAVIGATION BAR                                                        -->
  <!-- ===================================================================== -->
  <nav id="main-nav" class="bg-forest text-white sticky top-0 z-40 shadow-md transition-all">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <!-- Brand / Logo -->
        <a href="#" class="flex items-center gap-3 group">
          <div class="editable-img-wrapper w-10 h-10 rounded-full bg-cream flex items-center justify-center overflow-hidden border-2 border-gold shadow-sm shrink-0">
            <img id="site-logo-img" src="" alt="Seed Shield Africa Emblem" class="hidden w-full h-full object-cover" />
            <i id="site-logo-icon" class="fa-solid fa-seedling text-forest text-lg"></i>
            <button onclick="triggerImageChange('site-logo-img', event)" class="img-edit-btn absolute inset-0 bg-black/70 text-white text-[10px] font-bold items-center justify-center rounded-full cursor-pointer" title="Upload Custom Logo">
              <i class="fa-solid fa-camera"></i>
            </button>
          </div>
          <div>
            <span class="font-serif font-bold text-lg sm:text-xl tracking-tight text-white block leading-none">Seed Shield Africa</span>
            <span class="text-[10px] uppercase tracking-widest text-gold-light hidden sm:block mt-0.5">Western Uganda</span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <div class="hidden md:flex items-center space-x-7 text-sm font-medium">
          <a href="#about" class="hover:text-gold transition py-2">About</a>
          <a href="#pillars" class="hover:text-gold transition py-2">Core Pillars</a>
          <a href="#gallery" class="hover:text-gold transition py-2">Field Gallery</a>
          <a href="#news" class="hover:text-gold transition py-2">News &amp; Updates</a>
          <a href="#impact" class="hover:text-gold transition py-2">Impact &amp; KPIs</a>
          <a href="#contact" class="hover:text-gold transition py-2">Contact</a>
        </div>

        <!-- Admin Mode Trigger & Mobile Menu Button -->
        <div class="flex items-center gap-2">
          <button id="nav-admin-btn" onclick="openAdminLoginModal()" class="px-3.5 py-2 rounded-lg bg-forest-dark hover:bg-gold hover:text-slateDark text-gold-light border border-gold/40 text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 shadow-sm">
            <i class="fa-solid fa-lock text-xs"></i>
            <span>Run as Admin</span>
          </button>

          <button id="mobile-menu-btn" onclick="toggleMobileMenu()" class="md:hidden p-2.5 rounded-lg text-white hover:bg-forest-light focus:outline-none" aria-label="Toggle Menu">
            <i class="fa-solid fa-bars text-lg"></i>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Navigation Drawer -->
    <div id="mobile-menu" class="hidden md:hidden bg-forest-dark border-t border-forest-light px-4 pt-2 pb-4 space-y-1">
      <a href="#about" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-base font-medium hover:bg-forest">About</a>
      <a href="#pillars" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-base font-medium hover:bg-forest">Core Pillars</a>
      <a href="#gallery" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-base font-medium hover:bg-forest">Field Gallery</a>
      <a href="#news" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-base font-medium hover:bg-forest">News &amp; Updates</a>
      <a href="#impact" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-base font-medium hover:bg-forest">Impact &amp; KPIs</a>
      <a href="#contact" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-base font-medium hover:bg-forest">Contact</a>
    </div>
  </nav>

  <!-- ===================================================================== -->
  <!-- HERO BANNER                                                           -->
  <!-- ===================================================================== -->
  <header class="editable-img-wrapper relative bg-forest-dark text-white overflow-hidden">
    <!-- Hero Background Image -->
    <img
      id="hero-bg-img"
      src="https://images.unsplash.com/photo-1500937386664-56d1dfef3854?auto=format&fit=crop&w=1920&q=80"
      onerror="this.src='https://placehold.co/1920x900/2e5a36/faf9f6?text=Seed+Shield+Africa'"
      alt="Agricultural landscape in Western Uganda"
      class="absolute inset-0 w-full h-full object-cover opacity-35"
    />
    <div class="absolute inset-0 bg-gradient-to-b from-forest-dark/80 via-forest/75 to-slateDark/90"></div>

    <!-- Admin Change Hero Background Button -->
    <button onclick="triggerImageChange('hero-bg-img', event)" class="img-edit-btn absolute top-4 right-4 z-30 bg-slateDark/90 hover:bg-gold hover:text-slateDark text-white border border-gold px-4 py-2 rounded-xl text-xs sm:text-sm font-bold shadow-lg items-center gap-2 cursor-pointer transition">
      <i class="fa-solid fa-image"></i> Change Hero Banner Photo
    </button>

    <div class="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 py-24 sm:py-32 text-center">
      <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/10 backdrop-blur-sm border border-gold/40 text-gold text-xs sm:text-sm font-semibold tracking-wide uppercase mb-6">
        <i class="fa-solid fa-shield-halved"></i>
        <span id="hero-slogan" data-editable="true">Indigenous Conservation • Agri-Biotech • Eco-Tourism</span>
      </div>

      <h1 id="hero-title" data-editable="true" class="font-serif text-4xl sm:text-5xl md:text-6xl font-bold tracking-tight text-white mb-6 leading-tight">
        Seed Shield Africa
      </h1>

      <p id="hero-subtitle" data-editable="true" class="text-lg sm:text-xl text-cream/90 max-w-3xl mx-auto mb-10 leading-relaxed font-normal">
        An Integrated Agri-Biotech &amp; Eco-Tourism Engine for Climate Resilience and Food Sovereignty in Western Uganda (Ibanda, Kabarole, Rubirizi).
      </p>

      <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
        <a href="#pillars" class="w-full sm:w-auto px-8 py-3.5 rounded-xl bg-gold hover:bg-gold-dark text-slateDark font-bold text-base shadow-lg transition transform hover:-translate-y-0.5">
          Explore Our 4 Pillars
        </a>
        <a href="#gallery" class="w-full sm:w-auto px-8 py-3.5 rounded-xl bg-white/15 hover:bg-white/25 backdrop-blur-sm text-white border border-white/30 font-semibold text-base transition">
          View Field Work
        </a>
      </div>
    </div>
  </header>

  <!-- ===================================================================== -->
  <!-- MAIN CONTENT CONTAINER                                                -->
  <!-- ===================================================================== -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 sm:py-24 space-y-24 sm:space-y-32">

    <!-- =================================================================== -->
    <!-- SECTION 1: THE CHALLENGE & VISION                                   -->
    <!-- =================================================================== -->
    <section id="about" class="scroll-mt-24">
      <div class="max-w-4xl mx-auto text-center">
        <span class="text-xs font-bold uppercase tracking-widest text-forest bg-forest/10 px-3.5 py-1.5 rounded-full">Our Mission &amp; Context</span>
        <h2 id="about-heading" data-editable="true" class="font-serif text-3xl sm:text-4xl font-bold text-forest mt-4 mb-3">
          The Challenge &amp; Vision
        </h2>
        <div class="w-16 h-1 bg-gold mx-auto rounded-full mb-8"></div>

        <div class="bg-white rounded-2xl p-6 sm:p-10 shadow-sm border border-stone-200/80 text-left sm:text-center space-y-5">
          <p id="about-p1" data-editable="true" class="text-base sm:text-lg text-slateDark/90 leading-relaxed">
            Sub-Saharan Africa’s agricultural economies face severe vulnerabilities and crop failures driven by compounding climate shocks, fragile monocultures, and the rapid disappearance of traditional farmer varieties. Across Western Uganda, smallholder farmers also experience devastating post-harvest losses due to inadequate drying infrastructure and humidity exposure.
          </p>
          <p id="about-p2" data-editable="true" class="text-base sm:text-lg text-slateDark/90 leading-relaxed">
            <strong>Seed Shield Africa</strong> bridges decentralized village seed vaults, solar drying post-harvest technologies, quantitative crop phenotyping, climate-smart intercropping packages, and immersive eco-agritourism to restore soil health, safeguard indigenous agrobiodiversity, and secure regional food sovereignty.
          </p>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SECTION 2: OUR CORE PILLARS (4 CARDS WITH EDITABLE IMAGES)          -->
    <!-- =================================================================== -->
    <section id="pillars" class="scroll-mt-24">
      <div class="text-center max-w-3xl mx-auto mb-14">
        <span class="text-xs font-bold uppercase tracking-widest text-forest bg-forest/10 px-3.5 py-1.5 rounded-full">Operational Architecture</span>
        <h2 id="pillars-heading" data-editable="true" class="font-serif text-3xl sm:text-4xl font-bold text-forest mt-4 mb-3">
          Our Core Pillars
        </h2>
        <div class="w-16 h-1 bg-gold mx-auto rounded-full mb-4"></div>
        <p id="pillars-sub" data-editable="true" class="text-slateDark/80 text-base sm:text-lg">
          A dual-impact social enterprise uniting grassroots conservation, post-harvest engineering, and scientific rigor.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
        <!-- Pillar 1 -->
        <article class="bg-white rounded-2xl overflow-hidden shadow-sm hover:shadow-md transition border border-stone-200/80 flex flex-col">
          <div class="editable-img-wrapper h-52 bg-forest/10 overflow-hidden">
            <img
              id="pillar-img-1"
              src="https://images.unsplash.com/photo-1592982537447-7440770cbfc9?auto=format&fit=crop&w=900&q=80"
              onerror="this.src='https://placehold.co/900x500/2e5a36/faf9f6?text=Village+Seed+Vaults'"
              alt="Decentralized Village Seed Vaults"
              class="w-full h-full object-cover"
            />
            <button onclick="triggerImageChange('pillar-img-1', event)" class="img-edit-btn absolute inset-0 bg-black/60 text-white font-bold text-sm items-center justify-center gap-2 cursor-pointer">
              <i class="fa-solid fa-camera"></i> Upload / Change Photo
            </button>
          </div>
          <div class="p-6 sm:p-8 flex-1 flex flex-col">
            <div class="flex items-center gap-3 mb-3">
              <span class="w-10 h-10 rounded-xl bg-forest text-white flex items-center justify-center font-bold shrink-0">
                <i class="fa-solid fa-vault"></i>
              </span>
              <h3 id="pillar-title-1" data-editable="true" class="font-serif text-xl font-bold text-forest">
                1. Decentralized Village Seed Vaults
              </h3>
            </div>
            <p id="pillar-desc-1" data-editable="true" class="text-slateDark/85 leading-relaxed text-sm sm:text-base">
              Establishing community-governed seed banks utilizing low-cost hermetic PICS bags and silica gel desiccation (maintaining 8–12% moisture control) across Ibanda, Kabarole, and Rubirizi to preserve climate-resilient traditional landraces.
            </p>
          </div>
        </article>

        <!-- Pillar 2 -->
        <article class="bg-white rounded-2xl overflow-hidden shadow-sm hover:shadow-md transition border border-stone-200/80 flex flex-col">
          <div class="editable-img-wrapper h-52 bg-gold/15 overflow-hidden">
            <img
              id="pillar-img-2"
              src="https://images.unsplash.com/photo-1509391366360-2e959784a276?auto=format&fit=crop&w=900&q=80"
              onerror="this.src='https://placehold.co/900x500/d4a373/2b2d42?text=Solar+Driers+%26+Post-Harvest'"
              alt="Solar Driers and Post-Harvest Tech"
              class="w-full h-full object-cover"
            />
            <button onclick="triggerImageChange('pillar-img-2', event)" class="img-edit-btn absolute inset-0 bg-black/60 text-white font-bold text-sm items-center justify-center gap-2 cursor-pointer">
              <i class="fa-solid fa-camera"></i> Upload / Change Photo
            </button>
          </div>
          <div class="p-6 sm:p-8 flex-1 flex flex-col">
            <div class="flex items-center gap-3 mb-3">
              <span class="w-10 h-10 rounded-xl bg-gold text-slateDark flex items-center justify-center font-bold shrink-0">
                <i class="fa-solid fa-sun"></i>
              </span>
              <h3 id="pillar-title-2" data-editable="true" class="font-serif text-xl font-bold text-forest">
                2. Solar Driers &amp; Post-Harvest Tech
              </h3>
            </div>
            <p id="pillar-desc-2" data-editable="true" class="text-slateDark/85 leading-relaxed text-sm sm:text-base">
              Equipping smallholder cooperatives with advanced solar driers and hermetic storage solutions to rapidly eliminate grain moisture, prevent aflatoxin contamination, and reduce post-harvest losses by 50%.
            </p>
          </div>
        </article>

        <!-- Pillar 3 -->
        <article class="bg-white rounded-2xl overflow-hidden shadow-sm hover:shadow-md transition border border-stone-200/80 flex flex-col">
          <div class="editable-img-wrapper h-52 bg-forest/10 overflow-hidden">
            <img
              id="pillar-img-3"
              src="https://images.unsplash.com/photo-1574943320219-553eb213f72d?auto=format&fit=crop&w=900&q=80"
              onerror="this.src='https://placehold.co/900x500/2e5a36/faf9f6?text=Quantitative+Phenotyping+%26+MET'"
              alt="Quantitative Phenotyping and Multi-Environment Trials"
              class="w-full h-full object-cover"
            />
            <button onclick="triggerImageChange('pillar-img-3', event)" class="img-edit-btn absolute inset-0 bg-black/60 text-white font-bold text-sm items-center justify-center gap-2 cursor-pointer">
              <i class="fa-solid fa-camera"></i> Upload / Change Photo
            </button>
          </div>
          <div class="p-6 sm:p-8 flex-1 flex flex-col">
            <div class="flex items-center gap-3 mb-3">
              <span class="w-10 h-10 rounded-xl bg-forest text-white flex items-center justify-center font-bold shrink-0">
                <i class="fa-solid fa-dna"></i>
              </span>
              <h3 id="pillar-title-3" data-editable="true" class="font-serif text-xl font-bold text-forest">
                3. Quantitative Phenotyping &amp; MET
              </h3>
            </div>
            <p id="pillar-desc-3" data-editable="true" class="text-slateDark/85 leading-relaxed text-sm sm:text-base">
              Partnering with Makerere University (MAKCSID) and NARO/ZARDIs to execute multi-environment trials (MET), R/Python biometric evaluations, and climate-smart intercropping pairing native grains with medicinal trees.
            </p>
          </div>
        </article>

        <!-- Pillar 4 -->
        <article class="bg-white rounded-2xl overflow-hidden shadow-sm hover:shadow-md transition border border-stone-200/80 flex flex-col">
          <div class="editable-img-wrapper h-52 bg-gold/15 overflow-hidden">
            <img
              id="pillar-img-4"
              src="https://images.unsplash.com/photo-1518531933037-91b2f5f229cc?auto=format&fit=crop&w=900&q=80"
              onerror="this.src='https://placehold.co/900x500/d4a373/2b2d42?text=Eco-Agritourism+%26+Heritage'"
              alt="Eco-Agritourism and Heritage Trails"
              class="w-full h-full object-cover"
            />
            <button onclick="triggerImageChange('pillar-img-4', event)" class="img-edit-btn absolute inset-0 bg-black/60 text-white font-bold text-sm items-center justify-center gap-2 cursor-pointer">
              <i class="fa-solid fa-camera"></i> Upload / Change Photo
            </button>
          </div>
          <div class="p-6 sm:p-8 flex-1 flex flex-col">
            <div class="flex items-center gap-3 mb-3">
              <span class="w-10 h-10 rounded-xl bg-gold text-slateDark flex items-center justify-center font-bold shrink-0">
                <i class="fa-solid fa-compass"></i>
              </span>
              <h3 id="pillar-title-4" data-editable="true" class="font-serif text-xl font-bold text-forest">
                4. Eco-Agritourism &amp; Heritage
              </h3>
            </div>
            <p id="pillar-desc-4" data-editable="true" class="text-slateDark/85 leading-relaxed text-sm sm:text-base">
              Monetizing conservation through experiential eco-agritourism hubs featuring guided native plant walking trails, interactive village seed vault tours, and traditional heritage culinary dining.
            </p>
          </div>
        </article>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SECTION 3: FIELD & INNOVATION GALLERY (DYNAMIC + ADMIN UPLOAD)      -->
    <!-- =================================================================== -->
    <section id="gallery" class="scroll-mt-24">
      <div class="text-center max-w-3xl mx-auto mb-14">
        <span class="text-xs font-bold uppercase tracking-widest text-forest bg-forest/10 px-3.5 py-1.5 rounded-full">Visual Documentation</span>
        <h2 id="gallery-heading" data-editable="true" class="font-serif text-3xl sm:text-4xl font-bold text-forest mt-4 mb-3">
          Field &amp; Innovation Gallery
        </h2>
        <div class="w-16 h-1 bg-gold mx-auto rounded-full mb-4"></div>
        <p id="gallery-sub" data-editable="true" class="text-slateDark/80 text-base sm:text-lg">
          Showcasing decentralized seed vaults, solar post-harvest drying, indigenous landraces, and community workshops in Western Uganda.
        </p>
      </div>

      <!-- Responsive Gallery Grid -->
      <div id="gallery-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Gallery Item 1 -->
        <div class="gallery-item group relative bg-white rounded-2xl overflow-hidden shadow-sm border border-stone-200/80 flex flex-col">
          <div class="relative h-60 overflow-hidden bg-stone-100">
            <img
              src="https://images.unsplash.com/photo-1523348837708-15d4a09cfac2?auto=format&fit=crop&w=800&q=80"
              onerror="this.src='https://placehold.co/800x600/2e5a36/faf9f6?text=Indigenous+Seed+Diversity'"
              alt="Indigenous Crop Landraces"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
            />
            <button onclick="deleteGalleryItem(this)" class="gallery-delete-btn hidden absolute top-3 right-3 bg-red-600 hover:bg-red-700 text-white w-9 h-9 rounded-full items-center justify-center shadow-lg cursor-pointer transition" title="Delete Photo">
              <i class="fa-solid fa-trash-can text-sm"></i>
            </button>
          </div>
          <div class="p-4 flex-1 flex items-center">
            <p data-editable="true" class="text-sm font-medium text-slateDark">
              Conserved indigenous legume and cereal landraces prepared for moisture-controlled storage.
            </p>
          </div>
        </div>

        <!-- Gallery Item 2 -->
        <div class="gallery-item group relative bg-white rounded-2xl overflow-hidden shadow-sm border border-stone-200/80 flex flex-col">
          <div class="relative h-60 overflow-hidden bg-stone-100">
            <img
              src="https://images.unsplash.com/photo-1595841696677-6489ff3f8cd1?auto=format&fit=crop&w=800&q=80"
              onerror="this.src='https://placehold.co/800x600/d4a373/2b2d42?text=Solar+Drying+Technology'"
              alt="Solar Post-Harvest Drying"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
            />
            <button onclick="deleteGalleryItem(this)" class="gallery-delete-btn hidden absolute top-3 right-3 bg-red-600 hover:bg-red-700 text-white w-9 h-9 rounded-full items-center justify-center shadow-lg cursor-pointer transition" title="Delete Photo">
              <i class="fa-solid fa-trash-can text-sm"></i>
            </button>
          </div>
          <div class="p-4 flex-1 flex items-center">
            <p data-editable="true" class="text-sm font-medium text-slateDark">
              Clean solar drying systems protecting harvested grains from humidity and post-harvest spoilage.
            </p>
          </div>
        </div>

        <!-- Gallery Item 3 -->
        <div class="gallery-item group relative bg-white rounded-2xl overflow-hidden shadow-sm border border-stone-200/80 flex flex-col">
          <div class="relative h-60 overflow-hidden bg-stone-100">
            <img
              src="https://images.unsplash.com/photo-1590682680695-43b964a3ae17?auto=format&fit=crop&w=800&q=80"
              onerror="this.src='https://placehold.co/800x600/2e5a36/faf9f6?text=Community+Workshops'"
              alt="Smallholder Farmer Cooperatives"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
            />
            <button onclick="deleteGalleryItem(this)" class="gallery-delete-btn hidden absolute top-3 right-3 bg-red-600 hover:bg-red-700 text-white w-9 h-9 rounded-full items-center justify-center shadow-lg cursor-pointer transition" title="Delete Photo">
              <i class="fa-solid fa-trash-can text-sm"></i>
            </button>
          </div>
          <div class="p-4 flex-1 flex items-center">
            <p data-editable="true" class="text-sm font-medium text-slateDark">
              Participatory farmer field workshops across Ibanda, Kabarole, and Rubirizi districts.
            </p>
          </div>
        </div>

        <!-- "+ Add Photo" Card (Visible ONLY in Admin Mode) -->
        <div id="add-gallery-card" onclick="openAddPhotoModal()" class="hidden min-h-[290px] rounded-2xl border-2 border-dashed border-forest/50 hover:border-forest bg-forest/5 hover:bg-forest/10 flex-col items-center justify-center p-6 text-center cursor-pointer transition group">
          <div class="w-14 h-14 rounded-full bg-forest text-white flex items-center justify-center text-2xl mb-3 group-hover:scale-110 transition shadow">
            <i class="fa-solid fa-plus"></i>
          </div>
          <h3 class="font-serif font-bold text-lg text-forest">Add Field Photo</h3>
          <p class="text-xs text-slateDark/75 mt-1 max-w-[220px]">
            Upload a photo from your phone/computer or paste an image link with a caption.
          </p>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SECTION 3B: NEWS & TRENDING UPDATES (DYNAMIC + ADMIN CMS)           -->
    <!-- =================================================================== -->
    <section id="news" class="scroll-mt-24">
      <div class="text-center max-w-3xl mx-auto mb-14">
        <span class="text-xs font-bold uppercase tracking-widest text-forest bg-forest/10 px-3.5 py-1.5 rounded-full">Latest Updates</span>
        <h2 id="news-heading" data-editable="true" class="font-serif text-3xl sm:text-4xl font-bold text-forest mt-4 mb-3">
          News &amp; Trending Updates
        </h2>
        <div class="w-16 h-1 bg-gold mx-auto rounded-full mb-4"></div>
        <p id="news-sub" data-editable="true" class="text-slateDark/80 text-base sm:text-lg">
          Field trial milestones, indigenous conservation breakthroughs, and post-harvest innovations across Western Uganda.
        </p>
      </div>

      <!-- Responsive News Grid -->
      <div id="news-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Starter News Card 1 -->
        <article class="news-item relative bg-white rounded-2xl p-6 shadow-sm hover:shadow-md transition border border-stone-200/80 flex flex-col justify-between" data-full-body="Across multi-environment plots in Western Uganda, Seed Shield Africa is conducting quantitative phenotyping on indigenous pumpkin (Cucurbita) landraces using standardized descriptors and biometric analysis in R/Python. By pairing farmers' traditional knowledge with rigorous multi-location evaluation across Ibanda, Kabarole, and Rubirizi, the trials identify drought-resilient, nutrient-dense varieties suited for community seed multiplication and village seed vaults.">
          <button onclick="deleteNewsItem(this)" class="news-delete-btn hidden absolute top-3 right-3 bg-red-600 hover:bg-red-700 text-white w-8 h-8 rounded-full items-center justify-center shadow cursor-pointer transition" title="Delete Update">
            <i class="fa-solid fa-trash-can text-xs"></i>
          </button>
          <div>
            <div class="flex items-center justify-between gap-2 mb-3 pr-8">
              <span class="news-tag px-3 py-1 rounded-full text-xs font-bold bg-forest/10 text-forest">Field Trials</span>
              <span class="news-date text-xs text-gray-500 font-medium">December 2026</span>
            </div>
            <h3 data-editable="true" class="news-title font-serif text-xl font-bold text-forest mb-2 leading-snug">
              Indigenous Pumpkin Phenotyping Trials Across Western Uganda
            </h3>
            <p data-editable="true" class="news-summary text-sm text-slateDark/80 leading-relaxed mb-4">
              Evaluating drought-tolerant traditional pumpkin landraces across replicated field plots to strengthen decentralized community seed banks.
            </p>
          </div>
          <div class="pt-3 border-t border-stone-100 flex items-center justify-between">
            <button onclick="openArticleModal(this)" class="text-sm font-bold text-forest hover:text-gold-dark transition inline-flex items-center gap-1.5">
              Read More <i class="fa-solid fa-arrow-right text-xs"></i>
            </button>
          </div>
        </article>

        <!-- Starter News Card 2 -->
        <article class="news-item relative bg-white rounded-2xl p-6 shadow-sm hover:shadow-md transition border border-stone-200/80 flex flex-col justify-between" data-full-body="Post-harvest humidity and storage pests are among the leading causes of seed viability loss and grain spoilage for smallholder farmers. Seed Shield Africa integrates clean solar drying with triple-layer hermetic PICS bags and silica gel desiccation to keep seed moisture within the 8–12% safe window—preserving high germination rates and helping cooperatives reduce post-harvest losses by up to 50% without chemical pesticides.">
          <button onclick="deleteNewsItem(this)" class="news-delete-btn hidden absolute top-3 right-3 bg-red-600 hover:bg-red-700 text-white w-8 h-8 rounded-full items-center justify-center shadow cursor-pointer transition" title="Delete Update">
            <i class="fa-solid fa-trash-can text-xs"></i>
          </button>
          <div>
            <div class="flex items-center justify-between gap-2 mb-3 pr-8">
              <span class="news-tag px-3 py-1 rounded-full text-xs font-bold bg-gold/25 text-slateDark">Trending</span>
              <span class="news-date text-xs text-gray-500 font-medium">November 2026</span>
            </div>
            <h3 data-editable="true" class="news-title font-serif text-xl font-bold text-forest mb-2 leading-snug">
              Solar Drying &amp; Hermetic PICS Storage Cut Seed Losses
            </h3>
            <p data-editable="true" class="news-summary text-sm text-slateDark/80 leading-relaxed mb-4">
              How clean solar driers paired with airtight PICS bags maintain 8–12% seed moisture and chemical-free protection for village seed vaults.
            </p>
          </div>
          <div class="pt-3 border-t border-stone-100 flex items-center justify-between">
            <button onclick="openArticleModal(this)" class="text-sm font-bold text-forest hover:text-gold-dark transition inline-flex items-center gap-1.5">
              Read More <i class="fa-solid fa-arrow-right text-xs"></i>
            </button>
          </div>
        </article>

        <!-- "+ Post Update" Card (Visible ONLY in Admin Mode) -->
        <div id="add-news-card" onclick="openAddNewsModal()" class="hidden min-h-[250px] rounded-2xl border-2 border-dashed border-gold hover:border-forest bg-gold/10 hover:bg-forest/5 flex-col items-center justify-center p-6 text-center cursor-pointer transition group">
          <div class="w-14 h-14 rounded-full bg-gold text-slateDark flex items-center justify-center text-2xl mb-3 group-hover:scale-110 transition shadow">
            <i class="fa-solid fa-plus"></i>
          </div>
          <h3 class="font-serif font-bold text-lg text-forest">Post Update</h3>
          <p class="text-xs text-slateDark/75 mt-1 max-w-[220px]">
            Publish a new field trial milestone, research update, or community announcement.
          </p>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SECTION 4: IMPACT & KPIs TABLE                                      -->
    <!-- =================================================================== -->
    <section id="impact" class="scroll-mt-24">
      <div class="text-center max-w-3xl mx-auto mb-12">
        <span class="text-xs font-bold uppercase tracking-widest text-forest bg-forest/10 px-3.5 py-1.5 rounded-full">Measurable Outcomes</span>
        <h2 id="impact-heading" data-editable="true" class="font-serif text-3xl sm:text-4xl font-bold text-forest mt-4 mb-3">
          Key Performance Indicators (KPIs)
        </h2>
        <div class="w-16 h-1 bg-gold mx-auto rounded-full"></div>
      </div>

      <div class="bg-white rounded-2xl shadow-sm border border-stone-200/80 overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-forest text-white text-sm uppercase tracking-wider">
                <th class="py-4 px-6 font-bold">Category</th>
                <th class="py-4 px-6 font-bold">Key Performance Indicator (KPI)</th>
                <th class="py-4 px-6 font-bold">Target / Milestone</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-stone-200 text-sm sm:text-base">
              <tr class="hover:bg-cream/60 transition">
                <td data-editable="true" class="py-4 px-6 font-bold text-forest">Conservation</td>
                <td data-editable="true" class="py-4 px-6 text-slateDark">Indigenous Landraces &amp; Medicinal Trees Preserved</td>
                <td data-editable="true" class="py-4 px-6 font-semibold text-slateDark">15+ traditional varieties &amp; 5+ medicinal tree species</td>
              </tr>
              <tr class="hover:bg-cream/60 transition">
                <td data-editable="true" class="py-4 px-6 font-bold text-forest">Post-Harvest</td>
                <td data-editable="true" class="py-4 px-6 text-slateDark">Solar Drier &amp; Hermetic Storage Deployment</td>
                <td data-editable="true" class="py-4 px-6 font-semibold text-slateDark">-50% smallholder storage loss target via solar driers</td>
              </tr>
              <tr class="hover:bg-cream/60 transition">
                <td data-editable="true" class="py-4 px-6 font-bold text-forest">Agronomic Rigor</td>
                <td data-editable="true" class="py-4 px-6 text-slateDark">Multi-Environment Trials (MET) &amp; Biometrics</td>
                <td data-editable="true" class="py-4 px-6 font-semibold text-slateDark">MET across 6 locations with 3 replications</td>
              </tr>
              <tr class="hover:bg-cream/60 transition">
                <td data-editable="true" class="py-4 px-6 font-bold text-forest">Enterprise</td>
                <td data-editable="true" class="py-4 px-6 text-slateDark">Decentralized Vaults &amp; Eco-Tourism Hubs</td>
                <td data-editable="true" class="py-4 px-6 font-semibold text-slateDark">3 operational village seed vaults (Ibanda, Kabarole, Rubirizi)</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SECTION 5: PARTNER WITH US & CONTACT                                -->
    <!-- =================================================================== -->
    <section id="contact" class="scroll-mt-24">
      <div class="bg-forest rounded-3xl p-6 sm:p-10 lg:p-14 text-white shadow-xl relative overflow-hidden">
        <div class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-10 items-center">
          <!-- Left Column: Existing Founder Info & Email Actions -->
          <div class="lg:col-span-6 text-left space-y-6">
            <div>
              <span class="inline-block px-3.5 py-1 rounded-full bg-gold/20 text-gold text-xs font-bold uppercase tracking-widest mb-4">
                Collaborate With Us
              </span>
              <h2 id="contact-heading" data-editable="true" class="font-serif text-3xl sm:text-4xl font-bold mb-4">
                Partner With Seed Shield Africa
              </h2>
              <p id="contact-desc" data-editable="true" class="text-cream/90 text-base sm:text-lg leading-relaxed">
                We welcome research institutions, agricultural producer organizations, eco-tourism partners, and climate-smart grant funders to scale resilient seed systems across East Africa.
              </p>
            </div>

            <div class="bg-white/10 backdrop-blur-sm border border-white/20 rounded-2xl p-5">
              <p id="contact-founder" data-editable="true" class="font-bold text-lg text-gold">
                Lead Founder: Abarinda Dominic Savio
              </p>
              <p id="contact-affiliation" data-editable="true" class="text-sm text-cream/90 mt-1">
                Makerere University Centre for Soybean Improvement and Development (MAKCSID) • Western Uganda
              </p>
            </div>

            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3">
              <a id="contact-email-link" href="mailto:abarinda.dominic@makerere.ac.ug" class="px-6 py-3.5 rounded-xl bg-gold hover:bg-gold-dark text-slateDark font-bold text-sm sm:text-base shadow-lg transition inline-flex items-center justify-center gap-2">
                <i class="fa-solid fa-envelope"></i>
                <span id="contact-email-text" data-editable="true">abarinda.dominic@makerere.ac.ug</span>
              </a>
              <button onclick="copyEmailAddress()" class="px-5 py-3.5 rounded-xl bg-white/15 hover:bg-white/25 text-white font-semibold text-sm transition inline-flex items-center justify-center gap-2">
                <i class="fa-solid fa-copy"></i> Copy Email
              </button>
            </div>
          </div>

          <!-- Right Column: Partner / Contact Inquiry Form -->
          <div class="lg:col-span-6">
            <div class="bg-white text-slateDark rounded-2xl p-6 sm:p-8 shadow-lg">
              <h3 class="font-serif text-xl sm:text-2xl font-bold text-forest mb-1">Send a Partnership Inquiry</h3>
              <p class="text-xs sm:text-sm text-gray-500 mb-5">Your message is saved directly to the Seed Shield Africa Admin Inbox.</p>

              <form id="partner-inquiry-form" onsubmit="submitPartnerInquiry(event)" class="space-y-4">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label for="inq-name" class="block text-xs font-bold uppercase text-gray-500 mb-1">Full Name *</label>
                    <input type="text" id="inq-name" required placeholder="Your full name" class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 focus:border-forest focus:ring-2 focus:ring-forest/20 outline-none text-sm" />
                  </div>
                  <div>
                    <label for="inq-org" class="block text-xs font-bold uppercase text-gray-500 mb-1">Organization</label>
                    <input type="text" id="inq-org" placeholder="Institution / NGO / Group" class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 focus:border-forest focus:ring-2 focus:ring-forest/20 outline-none text-sm" />
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label for="inq-email" class="block text-xs font-bold uppercase text-gray-500 mb-1">Email Address *</label>
                    <input type="email" id="inq-email" required placeholder="name@organization.org" class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 focus:border-forest focus:ring-2 focus:ring-forest/20 outline-none text-sm" />
                  </div>
                  <div>
                    <label for="inq-type" class="block text-xs font-bold uppercase text-gray-500 mb-1">Partnership Type *</label>
                    <select id="inq-type" required class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 focus:border-forest focus:ring-2 focus:ring-forest/20 outline-none text-sm bg-white">
                      <option value="Research / Academic">Research / Academic</option>
                      <option value="Seed Systems / LSB">Seed Systems / LSB</option>
                      <option value="Grant / Funder">Grant / Funder</option>
                      <option value="Eco-Agritourism">Eco-Agritourism</option>
                      <option value="General Inquiry">General Inquiry</option>
                    </select>
                  </div>
                </div>

                <div>
                  <label for="inq-message" class="block text-xs font-bold uppercase text-gray-500 mb-1">Message *</label>
                  <textarea id="inq-message" rows="3" required placeholder="Share how you would like to collaborate with Seed Shield Africa..." class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 focus:border-forest focus:ring-2 focus:ring-forest/20 outline-none text-sm"></textarea>
                </div>

                <button type="submit" class="w-full py-3 rounded-xl bg-forest hover:bg-forest-dark text-white font-bold text-sm shadow transition flex items-center justify-center gap-2">
                  <i class="fa-solid fa-paper-plane"></i> Submit Inquiry
                </button>
              </form>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ===================================================================== -->
  <!-- FOOTER                                                                -->
  <!-- ===================================================================== -->
  <footer class="bg-slateDark text-gray-300 py-12 px-4 border-t border-gray-800">
    <div class="max-w-7xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6 text-center md:text-left">
      <div>
        <p class="font-serif font-bold text-xl text-white">Seed Shield Africa</p>
        <p id="footer-slogan" data-editable="true" class="text-xs text-gold mt-1">
          Indigenous Conservation • Agri-Biotech • Eco-Tourism
        </p>
        <p id="footer-copy" data-editable="true" class="text-xs text-gray-400 mt-2">
          &copy; 2026 Seed Shield Africa. Lead Founder: Abarinda Dominic Savio. All Rights Reserved.
        </p>
      </div>

      <div class="flex flex-wrap items-center justify-center gap-4 text-sm">
        <a href="#about" class="hover:text-gold transition">About</a>
        <a href="#pillars" class="hover:text-gold transition">Pillars</a>
        <a href="#gallery" class="hover:text-gold transition">Gallery</a>
        <a href="#news" class="hover:text-gold transition">News</a>
        <a href="#impact" class="hover:text-gold transition">KPIs</a>
        <button onclick="openAdminLoginModal()" class="text-gold hover:underline font-medium flex items-center gap-1.5">
          <i class="fa-solid fa-shield-halved text-xs"></i> Run as Admin
        </button>
      </div>
    </div>
  </footer>

  <!-- ===================================================================== -->
  <!-- HIDDEN FILE INPUT FOR REPLACING EXISTING IMAGES                       -->
  <!-- ===================================================================== -->
  <input type="file" id="hidden-image-picker" accept="image/*" class="hidden" onchange="handleSingleImageUpload(event)" />

  <!-- ===================================================================== -->
  <!-- MODAL 1: ADMIN LOGIN (PASSWORD GATE)                                  -->
  <!-- ===================================================================== -->
  <div id="admin-login-modal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 sm:p-8 shadow-2xl border border-stone-200">
      <div class="flex items-center justify-between mb-4">
        <div class="flex items-center gap-2.5">
          <div class="w-10 h-10 rounded-xl bg-forest text-white flex items-center justify-center">
            <i class="fa-solid fa-user-shield"></i>
          </div>
          <h3 class="font-serif text-xl font-bold text-slateDark">Run as Admin</h3>
        </div>
        <button onclick="closeModal('admin-login-modal')" class="text-gray-400 hover:text-slateDark p-1.5">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <p class="text-sm text-gray-600 mb-4">
        Enter your Admin PIN to edit website text, upload field photos, post news updates, manage partner inquiries, and export updated files.
      </p>

      <div class="mb-4">
        <label for="admin-pin-input" class="block text-xs font-bold uppercase text-gray-500 mb-1.5">Admin PIN / Password</label>
        <input
          type="password"
          id="admin-pin-input"
          placeholder="Enter PIN..."
          onkeydown="if(event.key==='Enter') verifyAdminLogin()"
          class="w-full px-4 py-3 rounded-xl border border-gray-300 focus:border-forest focus:ring-2 focus:ring-forest/20 outline-none text-slateDark font-medium"
        />
        <p class="text-xs text-gray-400 mt-1.5">
          Default PIN: <code class="bg-gray-100 px-1.5 py-0.5 rounded text-forest font-bold">seedshield2026</code>
        </p>
      </div>

      <div class="flex justify-end gap-2">
        <button onclick="closeModal('admin-login-modal')" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-gray-600 hover:bg-gray-100">
          Cancel
        </button>
        <button onclick="verifyAdminLogin()" class="px-6 py-2.5 rounded-xl text-sm font-bold bg-forest hover:bg-forest-dark text-white shadow">
          Unlock Admin Mode
        </button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 2: REPLACE IMAGE (UPLOAD FILE OR PASTE URL)                     -->
  <!-- ===================================================================== -->
  <div id="image-replace-modal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 sm:p-8 shadow-2xl border border-stone-200">
      <div class="flex items-center justify-between mb-4">
        <h3 class="font-serif text-xl font-bold text-forest">Update Image</h3>
        <button onclick="closeModal('image-replace-modal')" class="text-gray-400 hover:text-slateDark p-1.5">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <div class="space-y-4">
        <div>
          <label class="block text-xs font-bold uppercase text-gray-500 mb-1.5">Option 1: Upload from Phone / Computer</label>
          <button onclick="document.getElementById('hidden-image-picker').click()" class="w-full py-3.5 px-4 rounded-xl border-2 border-dashed border-forest/50 hover:border-forest bg-forest/5 hover:bg-forest/10 text-forest font-semibold text-sm flex items-center justify-center gap-2 transition">
            <i class="fa-solid fa-cloud-arrow-up text-lg"></i> Choose Photo File
          </button>
        </div>

        <div class="relative flex py-1 items-center">
          <div class="flex-grow border-t border-gray-200"></div>
          <span class="flex-shrink mx-3 text-xs text-gray-400 uppercase font-semibold">OR</span>
          <div class="flex-grow border-t border-gray-200"></div>
        </div>

        <div>
          <label for="replace-img-url-input" class="block text-xs font-bold uppercase text-gray-500 mb-1.5">Option 2: Paste Image URL</label>
          <div class="flex gap-2">
            <input
              type="url"
              id="replace-img-url-input"
              placeholder="https://example.com/photo.jpg"
              class="flex-1 px-3.5 py-2.5 rounded-xl border border-gray-300 focus:border-forest outline-none text-sm"
            />
            <button onclick="applyImageUrlReplacement()" class="px-4 py-2.5 rounded-xl bg-forest hover:bg-forest-dark text-white text-sm font-bold">
              Apply
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 3: ADD NEW GALLERY PHOTO                                        -->
  <!-- ===================================================================== -->
  <div id="add-photo-modal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 sm:p-8 shadow-2xl border border-stone-200">
      <div class="flex items-center justify-between mb-4">
        <h3 class="font-serif text-xl font-bold text-forest">Add Photo to Gallery</h3>
        <button onclick="closeModal('add-photo-modal')" class="text-gray-400 hover:text-slateDark p-1.5">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <div class="space-y-4">
        <div>
          <label class="block text-xs font-bold uppercase text-gray-500 mb-1.5">Upload Photo File</label>
          <input type="file" id="new-gallery-file" accept="image/*" class="w-full text-sm text-gray-600 file:mr-3 file:py-2 file:px-4 file:rounded-xl file:border-0 file:text-xs file:font-bold file:bg-forest file:text-white hover:file:bg-forest-dark cursor-pointer" />
        </div>

        <div>
          <label for="new-gallery-url" class="block text-xs font-bold uppercase text-gray-500 mb-1.5">Or Paste Image URL</label>
          <input type="url" id="new-gallery-url" placeholder="https://..." class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 focus:border-forest outline-none text-sm" />
        </div>

        <div>
          <label for="new-gallery-caption" class="block text-xs font-bold uppercase text-gray-500 mb-1.5">Photo Caption</label>
          <textarea id="new-gallery-caption" rows="2" placeholder="Describe this field activity, seed vault, or solar drier..." class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 focus:border-forest outline-none text-sm"></textarea>
        </div>

        <div class="flex justify-end gap-2 pt-2">
          <button onclick="closeModal('add-photo-modal')" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-gray-600 hover:bg-gray-100">
            Cancel
          </button>
          <button onclick="addNewGalleryItem()" class="px-6 py-2.5 rounded-xl text-sm font-bold bg-forest hover:bg-forest-dark text-white shadow">
            Add to Gallery
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 4: ADD NEW NEWS UPDATE                                          -->
  <!-- ===================================================================== -->
  <div id="add-news-modal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-lg w-full p-6 sm:p-8 shadow-2xl border border-stone-200">
      <div class="flex items-center justify-between mb-4">
        <h3 class="font-serif text-xl font-bold text-forest">Post News &amp; Update</h3>
        <button onclick="closeModal('add-news-modal')" class="text-gray-400 hover:text-slateDark p-1.5">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <div class="space-y-4">
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label for="new-news-tag" class="block text-xs font-bold uppercase text-gray-500 mb-1">Category Tag</label>
            <select id="new-news-tag" class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 focus:border-forest outline-none text-sm bg-white">
              <option value="Field Trials">Field Trials</option>
              <option value="Trending">Trending</option>
              <option value="Research">Research</option>
              <option value="Community">Community</option>
            </select>
          </div>
          <div>
            <label for="new-news-date" class="block text-xs font-bold uppercase text-gray-500 mb-1">Date</label>
            <input type="text" id="new-news-date" placeholder="e.g., December 2026" class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 focus:border-forest outline-none text-sm" />
          </div>
        </div>

        <div>
          <label for="new-news-title" class="block text-xs font-bold uppercase text-gray-500 mb-1">Headline *</label>
          <input type="text" id="new-news-title" placeholder="Enter update title..." class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 focus:border-forest outline-none text-sm" />
        </div>

        <div>
          <label for="new-news-summary" class="block text-xs font-bold uppercase text-gray-500 mb-1">Short Summary *</label>
          <textarea id="new-news-summary" rows="2" placeholder="Brief summary shown on the card..." class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 focus:border-forest outline-none text-sm"></textarea>
        </div>

        <div>
          <label for="new-news-body" class="block text-xs font-bold uppercase text-gray-500 mb-1">Full Article Body</label>
          <textarea id="new-news-body" rows="4" placeholder="Full details shown when visitors click Read More..." class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 focus:border-forest outline-none text-sm"></textarea>
        </div>

        <div class="flex justify-end gap-2 pt-2">
          <button onclick="closeModal('add-news-modal')" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-gray-600 hover:bg-gray-100">
            Cancel
          </button>
          <button onclick="addNewNewsItem()" class="px-6 py-2.5 rounded-xl text-sm font-bold bg-forest hover:bg-forest-dark text-white shadow">
            Publish Update
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 5: READ FULL ARTICLE MODAL                                      -->
  <!-- ===================================================================== -->
  <div id="article-reader-modal" class="hidden fixed inset-0 z-50 bg-black/65 backdrop-blur-sm flex items-center justify-center p-4" onclick="if(event.target===this) closeModal('article-reader-modal')">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[85vh] overflow-y-auto p-6 sm:p-8 shadow-2xl border border-stone-200 space-y-4">
      <div class="flex items-center justify-between border-b border-stone-200 pb-3">
        <div class="flex items-center gap-2.5">
          <span id="reader-tag" class="px-3 py-1 rounded-full text-xs font-bold bg-forest/10 text-forest"></span>
          <span id="reader-date" class="text-xs text-gray-500 font-medium"></span>
        </div>
        <button onclick="closeModal('article-reader-modal')" class="text-gray-400 hover:text-slateDark p-1.5">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>
      <h3 id="reader-title" class="font-serif text-2xl sm:text-3xl font-bold text-forest leading-snug"></h3>
      <p id="reader-summary" class="text-sm sm:text-base font-semibold text-slateDark/85"></p>
      <div id="reader-body" class="text-sm sm:text-base text-slateDark/90 leading-relaxed whitespace-pre-line"></div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 6: PARTNER INBOX MODAL (ADMIN ONLY)                             -->
  <!-- ===================================================================== -->
  <div id="partner-inbox-modal" class="hidden fixed inset-0 z-50 bg-black/65 backdrop-blur-sm flex items-center justify-center p-4" onclick="if(event.target===this) closeModal('partner-inbox-modal')">
    <div class="bg-cream rounded-2xl max-w-3xl w-full max-h-[88vh] flex flex-col overflow-hidden shadow-2xl border border-stone-200">
      <div class="bg-slateDark text-white px-6 py-4 flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-2.5">
          <span class="w-9 h-9 rounded-lg bg-gold text-slateDark flex items-center justify-center">
            <i class="fa-solid fa-inbox"></i>
          </span>
          <div>
            <h3 class="font-serif text-lg font-bold text-white">Partner &amp; Contact Inbox</h3>
            <p class="text-xs text-gray-300">Manage inquiries submitted through the website form.</p>
          </div>
        </div>
        <div class="flex items-center gap-2">
          <button onclick="downloadInquiriesCSV()" class="px-3.5 py-2 rounded-lg bg-gold hover:bg-gold-dark text-slateDark text-xs font-bold flex items-center gap-1.5 transition">
            <i class="fa-solid fa-file-csv"></i> Download CSV
          </button>
          <button onclick="closeModal('partner-inbox-modal')" class="text-gray-300 hover:text-white p-1.5">
            <i class="fa-solid fa-xmark text-lg"></i>
          </button>
        </div>
      </div>
      <div id="partner-inbox-list" class="p-6 overflow-y-auto space-y-3 flex-1"></div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 7: CHANGE ADMIN PIN                                             -->
  <!-- ===================================================================== -->
  <div id="pin-settings-modal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-2xl border border-stone-200">
      <h3 class="font-serif text-lg font-bold text-slateDark mb-2">Change Admin PIN</h3>
      <p class="text-xs text-gray-500 mb-4">Set a custom PIN saved in your browser for Admin Mode.</p>
      <input type="text" id="new-pin-input" placeholder="Enter new PIN (min 4 chars)" class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 focus:border-forest outline-none text-sm mb-4" />
      <div class="flex justify-end gap-2">
        <button onclick="closeModal('pin-settings-modal')" class="px-4 py-2 rounded-xl text-xs font-semibold text-gray-600 hover:bg-gray-100">Cancel</button>
        <button onclick="updateAdminPin()" class="px-4 py-2 rounded-xl text-xs font-bold bg-forest text-white">Save PIN</button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 8: CONFIRM RESET TO DEFAULT                                     -->
  <!-- ===================================================================== -->
  <div id="reset-confirm-modal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-2xl border border-stone-200">
      <h3 class="font-serif text-lg font-bold text-red-700 mb-2">Reset All Website Changes?</h3>
      <p class="text-sm text-gray-600 mb-5">This will clear your locally saved edits and restore the original Seed Shield Africa template.</p>
      <div class="flex justify-end gap-2">
        <button onclick="closeModal('reset-confirm-modal')" class="px-4 py-2 rounded-xl text-sm font-semibold text-gray-600 hover:bg-gray-100">Cancel</button>
        <button onclick="resetAllChanges()" class="px-4 py-2 rounded-xl text-sm font-bold bg-red-600 hover:bg-red-700 text-white">Yes, Reset</button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- TOAST NOTIFICATION BANNER                                             -->
  <!-- ===================================================================== -->
  <div id="toast-box" class="fixed bottom-5 right-5 z-50 transform translate-y-20 opacity-0 transition-all duration-300 pointer-events-none">
    <div class="bg-slateDark text-white px-5 py-3.5 rounded-xl shadow-2xl border-l-4 border-gold flex items-center gap-3 text-sm font-medium">
      <i id="toast-icon" class="fa-solid fa-circle-check text-gold text-base"></i>
      <span id="toast-msg">Saved successfully!</span>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- JAVASCRIPT: CMS ENGINE, NEWS, PARTNER INBOX & HTML EXPORTER           -->
  <!-- ===================================================================== -->
  <script>
    const STORAGE_KEY_CONTENT = 'seedshield_cms_content_v1';
    const STORAGE_KEY_PIN = 'seedshield_cms_pin_v1';
    const STORAGE_KEY_INBOX = 'seedshield_partner_inbox_v1';
    const DEFAULT_PIN = 'seedshield2026';

    let isAdminMode = false;
    let activeTargetImageId = null;

    // Show non-blocking toast notification
    function showToast(message, isError = false) {
      const box = document.getElementById('toast-box');
      const msg = document.getElementById('toast-msg');
      const icon = document.getElementById('toast-icon');

      msg.textContent = message;
      icon.className = isError
        ? 'fa-solid fa-circle-exclamation text-red-400 text-base'
        : 'fa-solid fa-circle-check text-gold text-base';

      box.classList.remove('translate-y-20', 'opacity-0');
      setTimeout(() => {
        box.classList.add('translate-y-20', 'opacity-0');
      }, 3400);
    }

    // Modal Helpers
    function openModal(id) {
      document.getElementById(id).classList.remove('hidden');
    }
    function closeModal(id) {
      document.getElementById(id).classList.add('hidden');
    }

    function toggleMobileMenu() {
      document.getElementById('mobile-menu').classList.toggle('hidden');
    }

    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    // Copy Email using execCommand fallback for iframe compatibility
    function copyEmailAddress() {
      const emailText = document.getElementById('contact-email-text').innerText.trim();
      const tempInput = document.createElement('input');
      tempInput.value = emailText;
      document.body.appendChild(tempInput);
      tempInput.select();
      try {
        document.execCommand('copy');
        showToast('Email copied: ' + emailText);
      } catch (err) {
        showToast('Could not copy email.', true);
      }
      document.body.removeChild(tempInput);
    }

    // Admin Login Flow
    function openAdminLoginModal() {
      if (isAdminMode) {
        showToast('Admin Edit Mode is already active.');
        return;
      }
      document.getElementById('admin-pin-input').value = '';
      openModal('admin-login-modal');
      setTimeout(() => document.getElementById('admin-pin-input').focus(), 100);
    }

    function verifyAdminLogin() {
      const entered = document.getElementById('admin-pin-input').value.trim();
      const savedPin = localStorage.getItem(STORAGE_KEY_PIN) || DEFAULT_PIN;

      if (entered === savedPin) {
        closeModal('admin-login-modal');
        enableAdminMode();
        showToast('Welcome, Admin! Click any text or image to edit.');
      } else {
        showToast('Incorrect PIN. Default is seedshield2026', true);
      }
    }

    function enableAdminMode() {
      isAdminMode = true;
      document.body.classList.add('admin-active');
      document.getElementById('admin-toolbar').classList.remove('hidden');
      document.getElementById('main-nav').classList.remove('top-0');
      document.getElementById('main-nav').classList.add('top-[60px]');
      document.getElementById('nav-admin-btn').classList.add('hidden');
      updateInboxUnreadBadge();

      document.querySelectorAll('[data-editable="true"]').forEach(el => {
        el.setAttribute('contenteditable', 'true');
      });
    }

    function exitAdminMode() {
      isAdminMode = false;
      document.body.classList.remove('admin-active');
      document.getElementById('admin-toolbar').classList.add('hidden');
      document.getElementById('main-nav').classList.remove('top-[60px]');
      document.getElementById('main-nav').classList.add('top-0');
      document.getElementById('nav-admin-btn').classList.remove('hidden');

      document.querySelectorAll('[data-editable="true"]').forEach(el => {
        el.removeAttribute('contenteditable');
      });

      syncContactEmailHref();
      showToast('Exited Admin Mode.');
    }

    function syncContactEmailHref() {
      const emailEl = document.getElementById('contact-email-text');
      const linkEl = document.getElementById('contact-email-link');
      if (emailEl && linkEl) {
        linkEl.href = 'mailto:' + emailEl.innerText.trim();
      }
    }

    // Compress uploaded image via Canvas so localStorage & exported HTML stay lightweight
    function compressImageFile(file, maxWidth = 1200, quality = 0.78) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = function (e) {
          const img = new Image();
          img.onload = function () {
            const canvas = document.createElement('canvas');
            let width = img.width;
            let height = img.height;

            if (width > maxWidth) {
              height = Math.round((height * maxWidth) / width);
              width = maxWidth;
            }

            canvas.width = width;
            canvas.height = height;
            const ctx = canvas.getContext('2d');
            ctx.drawImage(img, 0, 0, width, height);
            resolve(canvas.toDataURL('image/jpeg', quality));
          };
          img.onerror = reject;
          img.src = e.target.result;
        };
        reader.onerror = reject;
        reader.readAsDataURL(file);
      });
    }

    // Trigger Replacement for Hero, Logo, or Pillar Images
    function triggerImageChange(imgId, event) {
      if (event) event.preventDefault();
      activeTargetImageId = imgId;
      document.getElementById('replace-img-url-input').value = '';
      openModal('image-replace-modal');
    }

    async function handleSingleImageUpload(event) {
      const file = event.target.files[0];
      if (!file || !activeTargetImageId) return;

      try {
        const compressedDataUrl = await compressImageFile(file, activeTargetImageId === 'site-logo-img' ? 300 : 1280, 0.8);
        applyNewImageSource(activeTargetImageId, compressedDataUrl);
        closeModal('image-replace-modal');
        showToast('Photo updated! Remember to click Save or Download.');
      } catch (err) {
        showToast('Failed to process image file.', true);
      }
      event.target.value = '';
    }

    function applyImageUrlReplacement() {
      const url = document.getElementById('replace-img-url-input').value.trim();
      if (!url || !activeTargetImageId) {
        showToast('Please enter a valid image URL.', true);
        return;
      }
      applyNewImageSource(activeTargetImageId, url);
      closeModal('image-replace-modal');
      showToast('Image URL applied!');
    }

    function applyNewImageSource(imgId, src) {
      const imgEl = document.getElementById(imgId);
      if (!imgEl) return;
      imgEl.src = src;
      if (imgId === 'site-logo-img') {
        imgEl.classList.remove('hidden');
        const iconEl = document.getElementById('site-logo-icon');
        if (iconEl) iconEl.classList.add('hidden');
      }
    }

    // Gallery Management: Add & Delete
    function openAddPhotoModal() {
      document.getElementById('new-gallery-file').value = '';
      document.getElementById('new-gallery-url').value = '';
      document.getElementById('new-gallery-caption').value = '';
      openModal('add-photo-modal');
    }

    async function addNewGalleryItem() {
      const fileInput = document.getElementById('new-gallery-file');
      const urlInput = document.getElementById('new-gallery-url').value.trim();
      const captionInput = document.getElementById('new-gallery-caption').value.trim() || 'Seed Shield Africa field activity in Western Uganda.';

      let imageSrc = '';

      if (fileInput.files && fileInput.files[0]) {
        try {
          imageSrc = await compressImageFile(fileInput.files[0], 900, 0.78);
        } catch (e) {
          showToast('Error reading uploaded image.', true);
          return;
        }
      } else if (urlInput) {
        imageSrc = urlInput;
      } else {
        showToast('Please select a photo file or paste an image URL.', true);
        return;
      }

      const cardHTML = createGalleryCardElement(imageSrc, captionInput, isAdminMode);
      const grid = document.getElementById('gallery-grid');
      const addCard = document.getElementById('add-gallery-card');
      grid.insertBefore(cardHTML, addCard);

      closeModal('add-photo-modal');
      showToast('New photo added to gallery!');
    }

    function createGalleryCardElement(src, caption, editable) {
      const wrapper = document.createElement('div');
      wrapper.className = 'gallery-item group relative bg-white rounded-2xl overflow-hidden shadow-sm border border-stone-200/80 flex flex-col';
      wrapper.innerHTML = `
        <div class="relative h-60 overflow-hidden bg-stone-100">
          <img
            src="${src}"
            onerror="this.src='https://placehold.co/800x600/2e5a36/faf9f6?text=Seed+Shield+Africa'"
            alt="Field Gallery Photo"
            class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
          />
          <button onclick="deleteGalleryItem(this)" class="gallery-delete-btn hidden absolute top-3 right-3 bg-red-600 hover:bg-red-700 text-white w-9 h-9 rounded-full items-center justify-center shadow-lg cursor-pointer transition" title="Delete Photo">
            <i class="fa-solid fa-trash-can text-sm"></i>
          </button>
        </div>
        <div class="p-4 flex-1 flex items-center">
          <p data-editable="true" ${editable ? 'contenteditable="true"' : ''} class="text-sm font-medium text-slateDark"></p>
        </div>
      `;
      wrapper.querySelector('p').textContent = caption;
      return wrapper;
    }

    function deleteGalleryItem(btnEl) {
      const card = btnEl.closest('.gallery-item');
      if (card) {
        card.remove();
        showToast('Photo removed from gallery.');
      }
    }

    // News & Updates Management: Add, Delete & Read More Modal
    function getTagBadgeClass(tag) {
      if (tag === 'Trending') return 'bg-gold/25 text-slateDark';
      if (tag === 'Research') return 'bg-slateDark/10 text-slateDark';
      if (tag === 'Community') return 'bg-forest/15 text-forest-dark';
      return 'bg-forest/10 text-forest';
    }

    function createNewsCardElement(item, editable) {
      const article = document.createElement('article');
      article.className = 'news-item relative bg-white rounded-2xl p-6 shadow-sm hover:shadow-md transition border border-stone-200/80 flex flex-col justify-between';
      article.setAttribute('data-full-body', item.body || item.summary || '');

      const badgeClass = getTagBadgeClass(item.tag);
      article.innerHTML = `
        <button onclick="deleteNewsItem(this)" class="news-delete-btn hidden absolute top-3 right-3 bg-red-600 hover:bg-red-700 text-white w-8 h-8 rounded-full items-center justify-center shadow cursor-pointer transition" title="Delete Update">
          <i class="fa-solid fa-trash-can text-xs"></i>
        </button>
        <div>
          <div class="flex items-center justify-between gap-2 mb-3 pr-8">
            <span class="news-tag px-3 py-1 rounded-full text-xs font-bold ${badgeClass}"></span>
            <span class="news-date text-xs text-gray-500 font-medium"></span>
          </div>
          <h3 data-editable="true" ${editable ? 'contenteditable="true"' : ''} class="news-title font-serif text-xl font-bold text-forest mb-2 leading-snug"></h3>
          <p data-editable="true" ${editable ? 'contenteditable="true"' : ''} class="news-summary text-sm text-slateDark/80 leading-relaxed mb-4"></p>
        </div>
        <div class="pt-3 border-t border-stone-100 flex items-center justify-between">
          <button onclick="openArticleModal(this)" class="text-sm font-bold text-forest hover:text-gold-dark transition inline-flex items-center gap-1.5">
            Read More <i class="fa-solid fa-arrow-right text-xs"></i>
          </button>
        </div>
      `;
      article.querySelector('.news-tag').textContent = item.tag || 'Field Trials';
      article.querySelector('.news-date').textContent = item.date || '';
      article.querySelector('.news-title').textContent = item.title || '';
      article.querySelector('.news-summary').textContent = item.summary || '';
      return article;
    }

    function openAddNewsModal() {
      document.getElementById('new-news-tag').value = 'Field Trials';
      document.getElementById('new-news-date').value = new Date().toLocaleDateString('en-US', { month: 'long', year: 'numeric' });
      document.getElementById('new-news-title').value = '';
      document.getElementById('new-news-summary').value = '';
      document.getElementById('new-news-body').value = '';
      openModal('add-news-modal');
    }

    function addNewNewsItem() {
      const tag = document.getElementById('new-news-tag').value;
      const date = document.getElementById('new-news-date').value.trim() || 'December 2026';
      const title = document.getElementById('new-news-title').value.trim();
      const summary = document.getElementById('new-news-summary').value.trim();
      const body = document.getElementById('new-news-body').value.trim() || summary;

      if (!title || !summary) {
        showToast('Please enter both a headline and short summary.', true);
        return;
      }

      const card = createNewsCardElement({ tag, date, title, summary, body }, isAdminMode);
      const grid = document.getElementById('news-grid');
      grid.insertBefore(card, grid.firstChild);

      closeModal('add-news-modal');
      showToast('Update posted! Click Save or Download to keep permanently.');
    }

    function deleteNewsItem(btnEl) {
      const card = btnEl.closest('.news-item');
      if (card) {
        card.remove();
        showToast('Update removed.');
      }
    }

    function openArticleModal(btnEl) {
      const card = btnEl.closest('.news-item');
      if (!card) return;
      document.getElementById('reader-tag').textContent = card.querySelector('.news-tag').textContent;
      document.getElementById('reader-date').textContent = card.querySelector('.news-date').textContent;
      document.getElementById('reader-title').textContent = card.querySelector('.news-title').textContent;
      document.getElementById('reader-summary').textContent = card.querySelector('.news-summary').textContent;
      document.getElementById('reader-body').textContent = card.getAttribute('data-full-body') || card.querySelector('.news-summary').textContent;
      openModal('article-reader-modal');
    }

    // Partner & Contact Inquiry Inbox
    function getPartnerInquiries() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEY_INBOX) || '[]');
      } catch (e) {
        return [];
      }
    }

    function savePartnerInquiries(list) {
      localStorage.setItem(STORAGE_KEY_INBOX, JSON.stringify(list));
      updateInboxUnreadBadge();
    }

    function updateInboxUnreadBadge() {
      const unreadCount = getPartnerInquiries().filter(item => item.status !== 'Reviewed').length;
      const badge = document.getElementById('inbox-unread-badge');
      if (badge) badge.textContent = unreadCount;
    }

    function submitPartnerInquiry(event) {
      event.preventDefault();
      const inquiry = {
        id: 'inq_' + Date.now(),
        timestamp: new Date().toLocaleString(),
        name: document.getElementById('inq-name').value.trim(),
        org: document.getElementById('inq-org').value.trim() || 'Independent',
        email: document.getElementById('inq-email').value.trim(),
        type: document.getElementById('inq-type').value,
        message: document.getElementById('inq-message').value.trim(),
        status: 'New'
      };

      const list = getPartnerInquiries();
      list.unshift(inquiry);
      savePartnerInquiries(list);

      document.getElementById('partner-inquiry-form').reset();
      showToast('Thank you! Your inquiry has been received.');
    }

    function openPartnerInboxModal() {
      renderPartnerInbox();
      openModal('partner-inbox-modal');
    }

    function renderPartnerInbox() {
      const container = document.getElementById('partner-inbox-list');
      const list = getPartnerInquiries();
      if (!list.length) {
        container.innerHTML = `<div class="bg-white rounded-xl p-8 text-center text-sm text-gray-500 border border-stone-200">No partner inquiries submitted yet.</div>`;
        return;
      }

      container.innerHTML = list.map(item => `
        <div class="bg-white rounded-xl p-4 sm:p-5 border ${item.status === 'Reviewed' ? 'border-stone-200 opacity-85' : 'border-gold'} shadow-sm space-y-2">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex flex-wrap items-center gap-2 text-xs">
              <span class="px-2.5 py-0.5 rounded-full font-bold ${item.status === 'Reviewed' ? 'bg-gray-200 text-gray-700' : 'bg-gold/30 text-slateDark'}">${escapeHtml(item.status)}</span>
              <span class="font-bold text-forest">${escapeHtml(item.type)}</span>
              <span class="text-gray-400">• ${escapeHtml(item.timestamp)}</span>
            </div>
            <div class="flex items-center gap-2">
              <button onclick="toggleInquiryStatus('${item.id}')" class="px-3 py-1 rounded-lg text-xs font-semibold ${item.status === 'Reviewed' ? 'bg-forest/10 text-forest' : 'bg-forest text-white'} hover:opacity-90 transition">
                ${item.status === 'Reviewed' ? 'Mark as New' : 'Mark Reviewed'}
              </button>
              <button onclick="deleteInquiryItem('${item.id}')" class="p-1.5 rounded-lg text-red-600 hover:bg-red-50 transition" title="Delete Inquiry">
                <i class="fa-solid fa-trash-can text-xs"></i>
              </button>
            </div>
          </div>
          <p class="font-bold text-sm text-slateDark">${escapeHtml(item.name)} <span class="font-normal text-gray-500">(${escapeHtml(item.org)})</span> — <a href="mailto:${escapeHtml(item.email)}" class="text-forest underline">${escapeHtml(item.email)}</a></p>
          <p class="text-sm text-slateDark/85 bg-cream p-3 rounded-lg whitespace-pre-line">${escapeHtml(item.message)}</p>
        </div>
      `).join('');
    }

    function toggleInquiryStatus(id) {
      const list = getPartnerInquiries().map(item => {
        if (item.id === id) {
          return { ...item, status: item.status === 'Reviewed' ? 'New' : 'Reviewed' };
        }
        return item;
      });
      savePartnerInquiries(list);
      renderPartnerInbox();
    }

    function deleteInquiryItem(id) {
      const list = getPartnerInquiries().filter(item => item.id !== id);
      savePartnerInquiries(list);
      renderPartnerInbox();
      showToast('Inquiry deleted.');
    }

    function downloadInquiriesCSV() {
      const list = getPartnerInquiries();
      if (!list.length) {
        showToast('No inquiries to export.', true);
        return;
      }
      const header = ['Timestamp', 'Status', 'Name', 'Organization', 'Email', 'Partnership Type', 'Message'];
      const rows = list.map(i => [i.timestamp, i.status, i.name, i.org, i.email, i.type, i.message.replace(/\r?\n/g, ' ')]
        .map(v => `"${String(v).replace(/"/g, '""')}"`).join(','));
      const csv = [header.join(','), ...rows].join('\n');
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'seedshield_partner_inquiries.csv';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('Downloaded partner inquiries CSV!');
    }

    // Save Current State to Browser localStorage (preserving exact key!)
    function saveToLocalStorage() {
      try {
        syncContactEmailHref();
        const editableTexts = {};
        document.querySelectorAll('[data-editable="true"][id]').forEach(el => {
          editableTexts[el.id] = el.innerHTML;
        });

        const kpiRows = [];
        document.querySelectorAll('#impact tbody tr').forEach(tr => {
          const cells = Array.from(tr.querySelectorAll('td')).map(td => td.innerHTML);
          kpiRows.push(cells);
        });

        const images = {
          'hero-bg-img': document.getElementById('hero-bg-img').src,
          'site-logo-img': document.getElementById('site-logo-img').src,
          'site-logo-visible': !document.getElementById('site-logo-img').classList.contains('hidden'),
          'pillar-img-1': document.getElementById('pillar-img-1').src,
          'pillar-img-2': document.getElementById('pillar-img-2').src,
          'pillar-img-3': document.getElementById('pillar-img-3').src,
          'pillar-img-4': document.getElementById('pillar-img-4').src,
        };

        const gallery = [];
        document.querySelectorAll('#gallery-grid .gallery-item').forEach(item => {
          const img = item.querySelector('img');
          const p = item.querySelector('p');
          if (img && p) {
            gallery.push({
              src: img.src,
              caption: p.innerText.trim()
            });
          }
        });

        const news = [];
        document.querySelectorAll('#news-grid .news-item').forEach(item => {
          news.push({
            tag: item.querySelector('.news-tag')?.innerText.trim() || 'Field Trials',
            date: item.querySelector('.news-date')?.innerText.trim() || '',
            title: item.querySelector('.news-title')?.innerText.trim() || '',
            summary: item.querySelector('.news-summary')?.innerText.trim() || '',
            body: item.getAttribute('data-full-body') || ''
          });
        });

        const payload = { editableTexts, kpiRows, images, gallery, news };
        localStorage.setItem(STORAGE_KEY_CONTENT, JSON.stringify(payload));
        showToast('All changes saved in your browser!');
      } catch (err) {
        showToast('Storage full! Try using smaller photos or Download HTML.', true);
      }
    }

    // Load Saved State from localStorage on Page Load
    function loadFromLocalStorage() {
      updateInboxUnreadBadge();
      const raw = localStorage.getItem(STORAGE_KEY_CONTENT);
      if (!raw) return;

      try {
        const data = JSON.parse(raw);

        if (data.editableTexts) {
          Object.entries(data.editableTexts).forEach(([id, html]) => {
            const el = document.getElementById(id);
            if (el) el.innerHTML = html;
          });
        }

        if (data.kpiRows && data.kpiRows.length) {
          const trs = document.querySelectorAll('#impact tbody tr');
          data.kpiRows.forEach((rowCells, idx) => {
            if (trs[idx]) {
              const tds = trs[idx].querySelectorAll('td');
              rowCells.forEach((cellHtml, cIdx) => {
                if (tds[cIdx]) tds[cIdx].innerHTML = cellHtml;
              });
            }
          });
        }

        if (data.images) {
          ['hero-bg-img', 'pillar-img-1', 'pillar-img-2', 'pillar-img-3', 'pillar-img-4'].forEach(id => {
            if (data.images[id]) {
              const img = document.getElementById(id);
              if (img) img.src = data.images[id];
            }
          });
          if (data.images['site-logo-visible'] && data.images['site-logo-img']) {
            applyNewImageSource('site-logo-img', data.images['site-logo-img']);
          }
        }

        if (data.gallery) {
          const grid = document.getElementById('gallery-grid');
          const addCard = document.getElementById('add-gallery-card');
          grid.querySelectorAll('.gallery-item').forEach(el => el.remove());

          data.gallery.forEach(item => {
            const card = createGalleryCardElement(item.src, item.caption, false);
            grid.insertBefore(card, addCard);
          });
        }

        if (data.news && Array.isArray(data.news)) {
          const newsGrid = document.getElementById('news-grid');
          const addNewsCard = document.getElementById('add-news-card');
          newsGrid.querySelectorAll('.news-item').forEach(el => el.remove());

          data.news.forEach(item => {
            const card = createNewsCardElement(item, false);
            newsGrid.insertBefore(card, addNewsCard);
          });
        }

        syncContactEmailHref();
      } catch (e) {
        console.error('Error loading saved CMS state:', e);
      }
    }

    // Export Clean Standalone HTML File with All Edits Baked In
    function exportStandaloneHTML() {
      syncContactEmailHref();

      const docClone = document.documentElement.cloneNode(true);

      const bodyClone = docClone.querySelector('body');
      bodyClone.classList.remove('admin-active');

      const toolbarClone = docClone.querySelector('#admin-toolbar');
      if (toolbarClone) toolbarClone.classList.add('hidden');

      const navClone = docClone.querySelector('#main-nav');
      if (navClone) {
        navClone.classList.remove('top-[60px]');
        navClone.classList.add('top-0');
      }

      const navBtnClone = docClone.querySelector('#nav-admin-btn');
      if (navBtnClone) navBtnClone.classList.remove('hidden');

      docClone.querySelectorAll('[contenteditable]').forEach(el => {
        el.removeAttribute('contenteditable');
      });

      [
        'admin-login-modal',
        'image-replace-modal',
        'add-photo-modal',
        'add-news-modal',
        'article-reader-modal',
        'partner-inbox-modal',
        'pin-settings-modal',
        'reset-confirm-modal'
      ].forEach(modalId => {
        const m = docClone.querySelector('#' + modalId);
        if (m) m.classList.add('hidden');
      });

      const finalHTML = '<!DOCTYPE html>\n' + docClone.outerHTML;
      const blob = new Blob([finalHTML], { type: 'text/html;charset=utf-8' });
      const url = URL.createObjectURL(blob);

      const a = document.createElement('a');
      a.href = url;
      a.download = 'index.html';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);

      showToast('Downloaded updated index.html! Ready to upload.');
    }

    // PIN Management & Reset
    function openPinSettingsModal() {
      document.getElementById('new-pin-input').value = '';
      openModal('pin-settings-modal');
    }

    function updateAdminPin() {
      const newPin = document.getElementById('new-pin-input').value.trim();
      if (newPin.length < 4) {
        showToast('PIN must be at least 4 characters.', true);
        return;
      }
      localStorage.setItem(STORAGE_KEY_PIN, newPin);
      closeModal('pin-settings-modal');
      showToast('Admin PIN updated!');
    }

    function openConfirmResetModal() {
      openModal('reset-confirm-modal');
    }

    function resetAllChanges() {
      localStorage.removeItem(STORAGE_KEY_CONTENT);
      closeModal('reset-confirm-modal');
      showToast('Resetting to default...');
      setTimeout(() => window.location.reload(), 600);
    }

    // Initialize saved content on page load
    window.addEventListener('DOMContentLoaded', loadFromLocalStorage);
  </script>
</body>
</html>
