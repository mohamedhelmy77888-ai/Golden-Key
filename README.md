# Golden-Key
Rent
<!DOCTYPE html>

<html class="light" lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<!-- Updated fonts to support Arabic (IBM Plex Sans Arabic) and English (Manrope/Inter) -->
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;600;700;800&amp;family=Inter:wght@400;500;600&amp;family=IBM+Plex+Sans+Arabic:wght@400;500;600;700&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<script id="tailwind-config">
      tailwind.config = {
        darkMode: "class",
        theme: {
          extend: {
            "colors": {
                    "on-tertiary-fixed-variant": "#812800",
                    "inverse-surface": "#2e3038",
                    "inverse-primary": "#b2c5ff",
                    "outline": "#737785",
                    "primary": "#0040a1",
                    "on-primary": "#ffffff",
                    "primary-container": "#0056d2",
                    "surface-tint": "#0056d2",
                    "outline-variant": "#c3c6d6",
                    "surface-bright": "#faf8ff",
                    "secondary-fixed": "#93f2f2",
                    "background": "#faf8ff",
                    "on-tertiary-fixed": "#380d00",
                    "on-primary-fixed-variant": "#0040a1",
                    "tertiary": "#822800",
                    "surface-container-lowest": "#ffffff",
                    "primary-fixed": "#dae2ff",
                    "tertiary-container": "#a93802",
                    "surface-container-high": "#e7e7f2",
                    "on-primary-fixed": "#001847",
                    "error": "#ba1a1a",
                    "tertiary-fixed-dim": "#ffb59b",
                    "secondary-fixed-dim": "#76d6d5",
                    "on-background": "#191b23",
                    "on-tertiary": "#ffffff",
                    "surface-container-low": "#f2f3fe",
                    "on-error-container": "#93000a",
                    "inverse-on-surface": "#f0f0fb",
                    "tertiary-fixed": "#ffdbcf",
                    "surface-container-highest": "#e1e2ec",
                    "surface-dim": "#d9d9e4",
                    "on-primary-container": "#ccd8ff",
                    "on-secondary-fixed": "#002020",
                    "on-tertiary-container": "#ffcebd",
                    "on-secondary-fixed-variant": "#004f4f",
                    "on-error": "#ffffff",
                    "surface-variant": "#e1e2ec",
                    "on-secondary-container": "#006e6e",
                    "secondary-container": "#90efef",
                    "surface-container": "#ededf8",
                    "surface": "#faf8ff",
                    "on-surface": "#191b23",
                    "secondary": "#006a6a",
                    "error-container": "#ffdad6",
                    "on-secondary": "#ffffff",
                    "primary-fixed-dim": "#b2c5ff",
                    "on-surface-variant": "#424654"
            },
            "borderRadius": {
                    "DEFAULT": "0.125rem",
                    "lg": "0.25rem",
                    "xl": "0.5rem",
                    "full": "0.75rem"
            },
            "fontFamily": {
                    "headline": ["Manrope", "IBM Plex Sans Arabic", "sans-serif"],
                    "body": ["Inter", "IBM Plex Sans Arabic", "sans-serif"],
                    "label": ["Inter", "IBM Plex Sans Arabic", "sans-serif"]
            }
          }
        }
      }
    </script>
<style>
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }
        .hide-scrollbar::-webkit-scrollbar {
            display: none;
        }
        /* RTL Helper Classes */
        [dir="rtl"] .material-symbols-outlined {
            transform: scaleX(-1);
        }
        /* Except specific icons that shouldn't flip */
        [dir="rtl"] .no-flip {
            transform: scaleX(1) !important;
        }
    </style>
<style>
        body {
          min-height: max(884px, 100dvh);
        }
    </style>
</head>
<body class="bg-background text-on-background font-body min-h-screen pb-32">
<!-- Top Navigation -->
<header class="fixed top-0 w-full z-50 bg-slate-50 dark:bg-slate-950 flex justify-between items-center px-6 py-4 w-full max-full mx-auto">
<div class="flex items-center gap-3">
<div class="w-10 h-10 rounded-full bg-surface-container-highest overflow-hidden">
<img alt="Broker Profile" class="w-full h-full object-cover" data-alt="Close-up portrait of a professional real estate broker in a sharp suit, bright minimalist office background, soft daylight" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDWYsEFIc0mwJE2QrZCcIgvMxW0IEA-SWCCkm0qr2FRdHfcfyI60jPsnj9YDgeByfxhsVuiLSZOgwiyhBJuzZ1-M7QpQqAQ0C1ImQAn3qb0Va8h2xpFWK_xxTFmksQVUShyQd4N_JuELUPzecsicG6HXjMWe3gTdt1HE2nx6MXgT3Qek14FwNwNqLYd8zN547YXiNHeyxTCk1d70yQzm-B2YezBMxbB3V4A5r8i9haDITa4o50uZfXuoLPhqSOU6ei4qoRgCFuTCQ"/>
</div>
<h1 class="font-headline tracking-tight font-bold text-xl text-blue-900 dark:text-blue-100">Architectural Ledger</h1>
</div>
<div class="flex items-center gap-2">
<!-- Language Switcher -->
<div class="flex bg-surface-container-low p-1 rounded-lg border border-outline-variant/20">
<button class="px-2 py-1 text-[11px] font-bold rounded-md bg-primary text-on-primary">EN</button>
<button class="px-2 py-1 text-[11px] font-bold rounded-md text-on-surface-variant hover:bg-surface-container-high" onclick="document.documentElement.dir = document.documentElement.dir === 'rtl' ? 'ltr' : 'rtl'; document.documentElement.lang = document.documentElement.dir === 'rtl' ? 'ar' : 'en';">AR</button>
</div>
<button class="w-10 h-10 flex items-center justify-center rounded-xl hover:bg-slate-200/50 dark:hover:bg-slate-800/50 transition-colors">
<span class="material-symbols-outlined text-blue-700 dark:text-blue-400 no-flip">notifications</span>
</button>
</div>
</header>
<main class="mt-20 px-6 max-w-7xl mx-auto">
<!-- Search and Filters Section -->
<section class="py-8 space-y-6">
<div class="flex flex-col md:flex-row gap-4 items-center">
<!-- Search Bar -->
<div class="relative flex-grow w-full">
<span class="material-symbols-outlined absolute left-4 rtl:left-auto rtl:right-4 top-1/2 -translate-y-1/2 text-outline no-flip">search</span>
<input class="w-full pl-12 rtl:pl-4 rtl:pr-12 pr-4 py-3.5 bg-surface-container-low border-none rounded-xl focus:ring-2 focus:ring-primary focus:bg-surface-container-highest transition-all font-body text-on-surface" placeholder="Search by address, building, or unit..." type="text"/>
</div>
<!-- Filter Group -->
<div class="flex gap-2 w-full md:w-auto">
<button class="flex items-center gap-2 px-4 py-3.5 bg-surface-container-lowest border border-outline-variant/20 rounded-xl hover:bg-surface-container-high transition-colors text-on-surface-variant font-medium">
<span class="material-symbols-outlined text-lg no-flip">payments</span>
<span class="font-label">Price <span class="text-[10px] opacity-60">(السعر)</span></span>
</button>
<button class="flex items-center gap-2 px-4 py-3.5 bg-surface-container-lowest border border-outline-variant/20 rounded-xl hover:bg-surface-container-high transition-colors text-on-surface-variant font-medium">
<span class="material-symbols-outlined text-lg no-flip">location_on</span>
<span class="font-label">Location <span class="text-[10px] opacity-60">(الموقع)</span></span>
</button>
<button class="flex items-center justify-center w-12 h-12 bg-primary text-on-primary rounded-xl hover:opacity-90 transition-opacity">
<span class="material-symbols-outlined no-flip">tune</span>
</button>
</div>
</div>
<!-- Quick Filter Chips -->
<div class="flex gap-2 overflow-x-auto hide-scrollbar py-2">
<div class="px-5 py-2 bg-secondary-container text-on-secondary-container rounded-full text-sm font-semibold whitespace-nowrap">All Rentals (الكل)</div>
<div class="px-5 py-2 bg-surface-container-highest text-on-surface-variant rounded-full text-sm font-semibold whitespace-nowrap hover:bg-surface-container-high transition-colors">Studio (ستوديو)</div>
<div class="px-5 py-2 bg-surface-container-highest text-on-surface-variant rounded-full text-sm font-semibold whitespace-nowrap hover:bg-surface-container-high transition-colors">1 Bedroom (غرفة)</div>
<div class="px-5 py-2 bg-surface-container-highest text-on-surface-variant rounded-full text-sm font-semibold whitespace-nowrap hover:bg-surface-container-high transition-colors">2+ Bedroom (غرفتين+)</div>
<div class="px-5 py-2 bg-surface-container-highest text-on-surface-variant rounded-full text-sm font-semibold whitespace-nowrap hover:bg-surface-container-high transition-colors">Penthouse (بنتهاوس)</div>
</div>
</section>
<!-- Properties Grid -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 pb-12">
<!-- Property Card 1 -->
<div class="group flex flex-col bg-surface-container-lowest rounded-xl overflow-hidden shadow-[0_20px_40px_rgba(25,27,35,0.04)] hover:shadow-[0_20px_40px_rgba(25,27,35,0.08)] transition-all">
<div class="relative h-64 overflow-hidden">
<img alt="Modern Apartment Living Room" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" data-alt="Sleek modern apartment living room with floor to ceiling windows, minimalist furniture, and warm sunset light hitting hardwood floors" src="https://lh3.googleusercontent.com/aida-public/AB6AXuCccz129x3WhI3HcsZw-76xPFowf3DJJRGKMbzJkNFZ2fIfUP7x-ntn0e3sKM7aRIQBUK_Ltkuyfdi5qIOcAmXlLzyDrofk8icyUCUqJm9VqVzVQC3MznhsUHdqghLSEBMqccap6LZauL2Ic3v3I0mnaCsZ-rBhzyiPnAb-AD2Tt0nMhdCJYEPGS06ta8rykWPREiAciDaF0rqGu6OPCGkPQm9aeNs8skRvJsbibGM3K7oI9SwLSm4ZeP9F8WeKTkpG6kG1Ut-h9w"/>
<div class="absolute top-4 left-4 rtl:left-auto rtl:right-4">
<span class="px-3 py-1 bg-secondary-fixed text-on-secondary-fixed text-[11px] font-bold uppercase tracking-widest rounded-full">Available (متاح)</span>
</div>
<div class="absolute bottom-4 left-4 right-4 rtl:flex-row-reverse flex justify-between items-end">
<div class="bg-white/80 backdrop-blur-md px-3 py-1.5 rounded-lg flex items-baseline gap-1">
<span class="text-primary font-headline font-extrabold text-xl tracking-tight">$3,200</span>
<span class="text-on-surface-variant text-xs font-semibold">/mo (شهرياً)</span>
</div>
<button class="w-10 h-10 rounded-full bg-white/90 backdrop-blur-sm flex items-center justify-center text-primary hover:bg-primary hover:text-on-primary transition-all">
<span class="material-symbols-outlined no-flip" style="font-variation-settings: 'FILL' 1;">favorite</span>
</button>
</div>
</div>
<div class="p-6 space-y-4">
<div>
<h3 class="font-headline font-bold text-lg text-on-surface leading-tight">The Sky Garden Penthouse</h3>
<p class="font-body text-sm text-on-surface-variant flex items-center mt-1">
<span class="material-symbols-outlined text-base mr-1 rtl:mr-0 rtl:ml-1 text-outline no-flip">location_on</span>
                        452 West 19th St, Chelsea, NY
                    </p>
</div>
<div class="flex items-center gap-4 pt-2 border-t border-surface-container-low rtl:flex-row-reverse">
<div class="flex items-center gap-1.5 text-on-surface-variant">
<span class="material-symbols-outlined text-lg no-flip">bed</span>
<span class="text-sm font-medium">2 Rooms</span>
</div>
<div class="flex items-center gap-1.5 text-on-surface-variant border-x border-surface-container-low px-4">
<span class="material-symbols-outlined text-lg no-flip">shower</span>
<span class="text-sm font-medium">1 Bath</span>
</div>
<div class="flex items-center gap-1.5 text-on-surface-variant">
<span class="material-symbols-outlined text-lg no-flip">square_foot</span>
<span class="text-sm font-medium">850 sqft</span>
</div>
</div>
</div>
</div>
<!-- Property Card 2 -->
<div class="group flex flex-col bg-surface-container-lowest rounded-xl overflow-hidden shadow-[0_20px_40px_rgba(25,27,35,0.04)] transition-all">
<div class="relative h-64 overflow-hidden">
<img alt="Loft Studio Interior" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" data-alt="Industrial chic loft studio with exposed brick walls, large arched windows, and emerald green velvet sofa in daylight" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBTbs0jPho6YBv7ZJYlOHgdm9FsMgsW5Nkhnx-aD_dHBXJLrBA09c2j4Ag-qXd6NSLahPO5zR3B89K9XXuCXpJOlx6UKpXFD_TtD1WilLsRie7Sz1Ik70A4z3OaTtp5H-UzXXQ-fSef5ZXoPiYGwcZolJ_j7xTDSC9-uiyevyVhx8dStbSQNksohQzosQEroVxUonf-5Y-4It3U52P2eMiPYpTeAJeiV33sYRHJgfkkXTAW8hjIaANbXM5ydW278nfbm8pkaObUhw"/>
<div class="absolute top-4 left-4 rtl:left-auto rtl:right-4">
<span class="px-3 py-1 bg-tertiary-fixed text-on-tertiary-fixed text-[11px] font-bold uppercase tracking-widest rounded-full">Rented (مؤجر)</span>
</div>
<div class="absolute bottom-4 left-4 right-4 rtl:flex-row-reverse flex justify-between items-end">
<div class="bg-white/80 backdrop-blur-md px-3 py-1.5 rounded-lg flex items-baseline gap-1">
<span class="text-primary font-headline font-extrabold text-xl tracking-tight">$2,850</span>
<span class="text-on-surface-variant text-xs font-semibold">/mo</span>
</div>
<button class="w-10 h-10 rounded-full bg-white/90 backdrop-blur-sm flex items-center justify-center text-on-surface-variant">
<span class="material-symbols-outlined no-flip">favorite</span>
</button>
</div>
</div>
<div class="p-6 space-y-4">
<div>
<h3 class="font-headline font-bold text-lg text-on-surface leading-tight">Ironworks Loft #402</h3>
<p class="font-body text-sm text-on-surface-variant flex items-center mt-1">
<span class="material-symbols-outlined text-base mr-1 rtl:mr-0 rtl:ml-1 text-outline no-flip">location_on</span>
                        112 North 6th St, Brooklyn, NY
                    </p>
</div>
<div class="flex items-center gap-4 pt-2 border-t border-surface-container-low rtl:flex-row-reverse">
<div class="flex items-center gap-1.5 text-on-surface-variant">
<span class="material-symbols-outlined text-lg no-flip">camera_video</span>
<span class="text-sm font-medium">Studio</span>
</div>
<div class="flex items-center gap-1.5 text-on-surface-variant border-x border-surface-container-low px-4">
<span class="material-symbols-outlined text-lg no-flip">shower</span>
<span class="text-sm font-medium">1 Bath</span>
</div>
<div class="flex items-center gap-1.5 text-on-surface-variant">
<span class="material-symbols-outlined text-lg no-flip">square_foot</span>
<span class="text-sm font-medium">620 sqft</span>
</div>
</div>
</div>
</div>
<!-- Add New Placeholder Card -->
<div class="flex flex-col items-center justify-center bg-surface-container-low border-2 border-dashed border-outline-variant/30 rounded-xl p-8 hover:bg-surface-container-highest/50 transition-all cursor-pointer group min-h-[400px]">
<div class="w-16 h-16 rounded-full bg-surface-container-lowest flex items-center justify-center text-primary group-hover:scale-110 transition-transform shadow-sm">
<span class="material-symbols-outlined text-3xl no-flip">add</span>
</div>
<p class="mt-4 font-headline font-bold text-on-surface-variant">List New Property (إضافة عقار)</p>
<p class="mt-2 text-sm text-outline text-center px-4">Add a new rental unit to your architectural ledger.</p>
</div>
</div>
</main>
<!-- Floating Action Button -->
<button class="fixed bottom-24 right-6 rtl:right-auto rtl:left-6 w-14 h-14 bg-primary text-on-primary rounded-full shadow-[0_12px_24px_rgba(0,64,161,0.25)] flex items-center justify-center hover:scale-105 active:scale-95 transition-all z-40 md:bottom-10">
<span class="material-symbols-outlined text-2xl no-flip">add_home</span>
</button>
<!-- Bottom Navigation -->
<nav class="fixed bottom-0 left-0 w-full flex justify-around items-center px-4 pb-6 pt-3 bg-white/80 dark:bg-slate-900/80 backdrop-blur-xl border-t border-slate-100/50 dark:border-slate-800/50 shadow-[0_-10px_40px_rgba(25,27,35,0.04)] z-50 rounded-t-xl">
<div class="flex flex-col items-center justify-center bg-blue-50 dark:bg-blue-900/30 text-blue-700 dark:text-blue-200 rounded-xl px-4 py-1">
<span class="material-symbols-outlined text-2xl no-flip">domain</span>
<span class="font-inter text-[11px] font-semibold uppercase tracking-wider mt-1">Properties</span>
</div>
<div class="flex flex-col items-center justify-center text-slate-400 dark:text-slate-500 px-4 py-1 hover:text-blue-500 dark:hover:text-blue-300 transition-all cursor-pointer">
<span class="material-symbols-outlined text-2xl no-flip">group</span>
<span class="font-inter text-[11px] font-semibold uppercase tracking-wider mt-1">Team</span>
</div>
<div class="flex flex-col items-center justify-center text-slate-400 dark:text-slate-500 px-4 py-1 hover:text-blue-500 dark:hover:text-blue-300 transition-all cursor-pointer">
<span class="material-symbols-outlined text-2xl no-flip">assignment</span>
<span class="font-inter text-[11px] font-semibold uppercase tracking-wider mt-1">Tasks</span>
</div>
<div class="flex flex-col items-center justify-center text-slate-400 dark:text-slate-500 px-4 py-1 hover:text-blue-500 dark:hover:text-blue-300 transition-all cursor-pointer">
<span class="material-symbols-outlined text-2xl no-flip">person</span>
<span class="font-inter text-[11px] font-semibold uppercase tracking-wider mt-1">Profile</span>
</div>
</nav>
</body></html>
