<!DOCTYPE html>

<html class="dark" lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>EHSAAS - Welcome</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@400;500;600;700;800&amp;family=Inter:wght@400;500;600&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<style>
        @keyframes shimmer {
            0% { transform: translateX(-150%) skewX(-20deg); }
            100% { transform: translateX(150%) skewX(-20deg); }
        }
        .shimmer-effect::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(
                90deg,
                transparent,
                rgba(255, 255, 255, 0.05),
                rgba(255, 255, 255, 0.1),
                rgba(255, 255, 255, 0.05),
                transparent
            );
            animation: shimmer 4s infinite linear;
        }
        .glass-panel {
            background: rgba(255, 255, 255, 0.04);
            backdrop-filter: blur(40px);
            border-top: 1px solid rgba(255, 255, 255, 0.15);
            border-left: 1px solid rgba(255, 255, 255, 0.1);
            border-right: 1px solid rgba(255, 255, 255, 0.05);
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }
        .aurora {
            filter: blur(120px);
            opacity: 0.4;
            mix-blend-mode: screen;
        }
    </style>
<script id="tailwind-config">
        tailwind.config = {
          darkMode: "class",
          theme: {
            extend: {
              "colors": {
                      "surface-container-low": "#191c20",
                      "on-secondary-fixed": "#180065",
                      "tertiary-container": "#00141b",
                      "on-error-container": "#ffdad6",
                      "on-tertiary": "#003543",
                      "surface-variant": "#323539",
                      "on-primary": "#2e2f41",
                      "error-container": "#93000a",
                      "on-primary-fixed": "#191a2c",
                      "on-surface-variant": "#c8c5cd",
                      "surface-container-lowest": "#0b0e12",
                      "secondary-fixed": "#e5deff",
                      "inverse-on-surface": "#2e3135",
                      "primary": "#c5c4dc",
                      "tertiary-fixed-dim": "#4cd6ff",
                      "tertiary-fixed": "#b7eaff",
                      "error": "#ffb4ab",
                      "surface-container-high": "#272a2f",
                      "surface": "#111418",
                      "surface-tint": "#c5c4dc",
                      "on-tertiary-container": "#0088a7",
                      "outline": "#919097",
                      "on-primary-fixed-variant": "#454559",
                      "on-secondary": "#2c138f",
                      "on-error": "#690005",
                      "on-tertiary-fixed-variant": "#004e60",
                      "primary-fixed-dim": "#c5c4dc",
                      "inverse-primary": "#5c5d71",
                      "on-secondary-fixed-variant": "#4432a5",
                      "inverse-surface": "#e1e2e8",
                      "tertiary": "#4cd6ff",
                      "on-background": "#e1e2e8",
                      "on-primary-container": "#7b7b91",
                      "outline-variant": "#47464c",
                      "on-surface": "#e1e2e8",
                      "background": "#111418",
                      "surface-container": "#1d2024",
                      "primary-fixed": "#e1e0f9",
                      "surface-container-highest": "#323539",
                      "secondary-container": "#4432a5",
                      "surface-bright": "#37393e",
                      "surface-dim": "#111418",
                      "secondary-fixed-dim": "#c7bfff",
                      "on-tertiary-fixed": "#001f28",
                      "on-secondary-container": "#b5abff",
                      "secondary": "#c7bfff",
                      "primary-container": "#0f1021"
              },
              "borderRadius": {
                      "DEFAULT": "0.25rem",
                      "lg": "0.5rem",
                      "xl": "0.75rem",
                      "full": "9999px"
              },
              "spacing": {
                      "md": "24px",
                      "lg": "48px",
                      "sm": "12px",
                      "gutter": "24px",
                      "xl": "80px",
                      "base": "8px",
                      "xs": "4px",
                      "container-max": "1200px"
              },
              "fontFamily": {
                      "headline-lg": ["Sora"],
                      "body-lg": ["Inter"],
                      "headline-md": ["Sora"],
                      "body-md": ["Inter"],
                      "label-md": ["Inter"],
                      "caption": ["Inter"],
                      "headline-lg-mobile": ["Sora"],
                      "display": ["Sora"]
              },
              "fontSize": {
                      "headline-lg": ["32px", {"lineHeight": "1.2", "letterSpacing": "-0.02em", "fontWeight": "600"}],
                      "body-lg": ["18px", {"lineHeight": "1.6", "fontWeight": "400"}],
                      "headline-md": ["24px", {"lineHeight": "1.3", "fontWeight": "500"}],
                      "body-md": ["16px", {"lineHeight": "1.6", "fontWeight": "400"}],
                      "label-md": ["14px", {"lineHeight": "1.2", "letterSpacing": "0.05em", "fontWeight": "600"}],
                      "caption": ["12px", {"lineHeight": "1.4", "fontWeight": "400"}],
                      "headline-lg-mobile": ["28px", {"lineHeight": "1.2", "fontWeight": "600"}],
                      "display": ["48px", {"lineHeight": "1.1", "letterSpacing": "-0.04em", "fontWeight": "600"}]
              }
            },
          },
        }
    </script>
<style>
    body {
      min-height: max(884px, 100dvh);
    }
  </style>
  </head>
<body class="bg-background text-on-surface selection:bg-tertiary/30 overflow-hidden">
<!-- Atmospheric Background Layers -->
<div class="fixed inset-0 z-0 bg-[#0B0E12]">
<div class="aurora absolute top-[-10%] left-[-10%] w-[60%] h-[60%] bg-secondary-container rounded-full animate-pulse"></div>
<div class="aurora absolute bottom-[-10%] right-[-10%] w-[50%] h-[50%] bg-tertiary-fixed-dim rounded-full transition-all duration-[10000ms]" id="aurora-2"></div>
<div class="aurora absolute top-[20%] right-[10%] w-[40%] h-[40%] bg-primary-container rounded-full"></div>
</div>
<!-- Main Content -->
<main class="relative z-10 min-h-screen flex flex-col items-center justify-center px-gutter text-center">
<!-- Centerpiece Logo Section -->
<div class="mb-lg group">
<div class="relative w-32 h-32 md:w-48 md:h-48 mx-auto flex items-center justify-center">
<!-- Abstract Geometric Logo -->
<div class="absolute inset-0 bg-white/5 rounded-full glass-panel shimmer-effect overflow-hidden transition-transform duration-700 group-hover:scale-110"></div>
<div class="relative flex items-center justify-center">
<!-- Geometric shapes suggesting growth & calmness -->
<svg class="w-20 h-20 md:w-32 md:h-32 transition-all duration-1000 group-hover:rotate-12" fill="none" height="120" viewbox="0 0 120 120" width="120" xmlns="http://www.w3.org/2000/svg">
<circle class="animate-[spin_20s_linear_infinite]" cx="60" cy="60" r="40" stroke="url(#logo_grad_1)" stroke-dasharray="4 4" stroke-width="2"></circle>
<path class="transition-all duration-500 group-hover:opacity-80" d="M60 20C60 20 40 45 40 65C40 76.0457 48.9543 85 60 85C71.0457 85 80 76.0457 80 65C80 45 60 20 60 20Z" fill="url(#logo_grad_2)"></path>
<path d="M60 40C60 40 50 55 50 65C50 70.5228 54.4772 75 60 75C65.5228 75 70 70.5228 70 65C70 55 60 40 60 40Z" fill="white" fill-opacity="0.2"></path>
<defs>
<lineargradient gradientunits="userSpaceOnUse" id="logo_grad_1" x1="20" x2="100" y1="20" y2="100">
<stop stop-color="#4cd6ff"></stop>
<stop offset="1" stop-color="#c7bfff"></stop>
</lineargradient>
<lineargradient gradientunits="userSpaceOnUse" id="logo_grad_2" x1="60" x2="60" y1="20" y2="85">
<stop stop-color="#c7bfff"></stop>
<stop offset="1" stop-color="#4cd6ff"></stop>
</lineargradient>
</defs>
</svg>
</div>
</div>
<h1 class="mt-md font-headline-lg-mobile text-headline-lg-mobile md:font-display md:text-display tracking-tight text-on-surface">
                EHSAAS
            </h1>
</div>
<!-- Emotional Welcome Quote -->
<div class="max-w-[480px] mx-auto space-y-sm animate-[fadeIn_1.5s_ease-out]">
<p class="font-headline-md text-headline-md text-primary/90 leading-relaxed italic">
                "A safe space for your soul to grow."
            </p>
<div class="w-12 h-[1px] bg-gradient-to-r from-transparent via-tertiary to-transparent mx-auto opacity-50"></div>
</div>
<!-- Action / Button -->
<div class="mt-xl flex flex-col items-center gap-base animate-[fadeIn_2s_ease-out]">
<button class="group relative px-xl py-md rounded-full overflow-hidden transition-all duration-500 hover:scale-105 active:scale-95" onclick="handleBegin()">
<!-- Button Background Gradient -->
<div class="absolute inset-0 bg-gradient-to-r from-secondary-container to-tertiary-fixed-dim transition-opacity duration-500 group-hover:opacity-90"></div>
<!-- Shine effect -->
<div class="shimmer-effect absolute inset-0"></div>
<span class="relative z-10 font-label-md text-label-md text-white flex items-center gap-xs">
                    Begin Journey
                    <span class="material-symbols-outlined transition-transform duration-300 group-hover:translate-x-1" data-icon="arrow_forward">arrow_forward</span>
</span>
</button>
<p class="font-caption text-caption text-outline/60 mt-sm tracking-widest uppercase">
                Tap to explore your inner sanctuary
            </p>
</div>
</main>
<!-- Success Indicator / Transition Mask -->
<div class="fixed inset-0 z-[100] bg-surface pointer-events-none opacity-0 transition-opacity duration-1000" id="transition-overlay"></div>
<script>
        // Micro-interactions and background motion
        document.addEventListener('mousemove', (e) => {
            const x = e.clientX / window.innerWidth;
            const y = e.clientY / window.innerHeight;
            
            const aurora2 = document.getElementById('aurora-2');
            aurora2.style.transform = `translate(${x * 50}px, ${y * 50}px)`;
        });

        function handleBegin() {
            const overlay = document.getElementById('transition-overlay');
            overlay.classList.remove('opacity-0');
            overlay.classList.add('opacity-100');
            
            // Interaction feedback
            console.log("Navigating to dashboard...");
            
            // In a real app, this would navigate to the next page
            setTimeout(() => {
                alert("Welcome to your sanctuary. Loading EHSAAS core modules...");
                overlay.classList.remove('opacity-100');
                overlay.classList.add('opacity-0');
            }, 1200);
        }

        // Auto-shimmer/pulse logic for ambiance
        const auroraColors = ['#4432a5', '#004e60', '#180065', '#2c138f'];
        let colorIndex = 0;
        setInterval(() => {
            const aurora1 = document.querySelector('.aurora');
            aurora1.style.backgroundColor = auroraColors[colorIndex];
            colorIndex = (colorIndex + 1) % auroraColors.length;
        }, 8000);
    </script>
<style>
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</body></html>