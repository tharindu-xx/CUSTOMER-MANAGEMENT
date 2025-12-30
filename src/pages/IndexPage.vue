<template>
  <q-page class="bg-black text-white font-inter overflow-hidden">
    
    <!-- Hero Section -->
    <section class="hero-section min-h-screen column justify-center items-center relative-position q-pa-md overflow-hidden">
      <!-- Premium Gradient Background -->
      <div class="absolute-full bg-elegant-gradient">
         <div class="absolute-full opacity-20" style="background-image: url('data:image/svg+xml,%3Csvg width=\'60\' height=\'60\' viewBox=\'0 0 60 60\' xmlns=\'http://www.w3.org/2000/svg\'%3E%3Cg fill=\'none\' fill-rule=\'evenodd\'%3E%3Cg fill=\'%23D00000\' fill-opacity=\'0.05\'%3E%3Cpath d=\'M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z\'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E');"></div>
      </div>
      
      <div class="container text-center relative-position z-10 q-pb-xl">
        <div class="q-mb-md">
           <q-chip color="red-10" text-color="white" icon="rocket" label="New: AI-Powered Insights" class="shadow-2" outline />
        </div>
        
        <h1 class="text-h2 text-md-h1 text-weight-bolder leading-tight q-mb-md">
          The <span class="text-gradient">Ultimate</span> CRM 
          <br />for Modern Business
        </h1>
        
        <p class="text-h6 text-grey-4 q-mb-xl max-w-700 mx-auto">
          Streamline your sales process, manage customer relationships, and grow your revenue with our intuitive capabilities.
        </p>
        
        <div class="row justify-center q-gutter-md q-mb-xl">
          <q-btn 
            size="lg" 
            no-caps 
            color="primary" 
            text-color="white" 
            label="Start Free Trial" 
            class="text-weight-bold q-px-xl rounded-borders shadow-red hover-scale transition-all"
          />
          <q-btn 
            size="lg" 
            no-caps 
            outline 
            color="white" 
            label="Book a Demo" 
            class="text-weight-bold q-px-xl rounded-borders hover-scale transition-all"
          />
        </div>

        <!-- Dashboard Abstract Visual -->
        <div class="dashboard-preview q-mt-xl opacity-0-slide-up bg-glass border-gray rounded-xl shadow-2xl q-pa-md q-mx-auto backdrop-blur" style="max-width: 1000px;">
           <div class="row q-col-gutter-md">
              <div class="col-12 col-md-3">
                 <div class="bg-card-glass q-pa-md rounded-lg h-full">
                    <div class="text-grey-4 text-caption q-mb-sm">Total Revenue</div>
                    <div class="text-h5 text-weight-bold text-white">$124,500</div>
                    <div class="text-green-4 text-caption">+15% from last month</div>
                 </div>
              </div>
              <div class="col-12 col-md-3">
                 <div class="bg-card-glass q-pa-md rounded-lg h-full">
                    <div class="text-grey-4 text-caption q-mb-sm">Active Leads</div>
                    <div class="text-h5 text-weight-bold text-white">452</div>
                    <div class="text-red-4 text-caption">Requires Attention</div>
                 </div>
              </div>
              <div class="col-12 col-md-3">
                 <div class="bg-card-glass q-pa-md rounded-lg h-full">
                    <div class="text-grey-4 text-caption q-mb-sm">Conversion Rate</div>
                    <div class="text-h5 text-weight-bold text-white">3.2%</div>
                    <div class="text-grey-4 text-caption">Stable</div>
                 </div>
              </div>
              <div class="col-12 col-md-3">
                 <div class="bg-card-glass q-pa-md rounded-lg h-full">
                    <div class="text-grey-4 text-caption q-mb-sm">Support Tickets</div>
                    <div class="text-h5 text-weight-bold text-white">12</div>
                    <div class="text-green-4 text-caption">All cleared</div>
                 </div>
              </div>
           </div>
           <!-- Real-looking Graph Area -->
           <div class="row q-mt-md">
              <div class="col-12">
                 <div class="bg-card-glass rounded-lg text-center overflow-hidden relative-position" style="height: 250px;">
                    <svg viewBox="0 0 500 150" preserveAspectRatio="none" class="fit" style="min-height: 100%;">
                      <defs>
                        <linearGradient id="chartGradient" x1="0" x2="0" y1="0" y2="1">
                          <stop offset="0%" stop-color="#D00000" stop-opacity="0.4"/>
                          <stop offset="100%" stop-color="#D00000" stop-opacity="0"/>
                        </linearGradient>
                      </defs>
                      <path d="M-10,160 L-10,120 Q50,80 100,100 T200,80 T300,120 T400,50 T510,80 V160 Z" fill="url(#chartGradient)" />
                      <path d="M-10,120 Q50,80 100,100 T200,80 T300,120 T400,50 T510,80" fill="none" stroke="#D00000" stroke-width="3" stroke-linecap="round" />
                    </svg>
                    <!-- Grid Lines Overlay -->
                    <div class="absolute-full row items-end q-pb-md q-px-md justify-between opacity-30" style="pointer-events: none;">
                        <div v-for="n in 6" :key="n" class="column items-center">
                            <div class="bg-grey-8" style="width: 1px; height: 100%;"></div>
                        </div>
                    </div>
                 </div>
              </div>
           </div>
        </div>
      </div>
    </section>

    <!-- Stats Section -->
    <section ref="statsSection" class="q-py-xl bg-dark-page border-y-dark">
      <div class="container row justify-around text-center">
        <div class="col-12 col-sm-3 q-mb-md">
           <div class="text-h3 text-primary text-weight-bolder">{{ displayedStats.users }}k+</div>
           <div class="text-grey-5 text-subtitle1">Active Users</div>
        </div>
        <div class="col-12 col-sm-3 q-mb-md">
           <div class="text-h3 text-white text-weight-bolder">{{ displayedStats.satisfaction }}%</div>
           <div class="text-grey-5 text-subtitle1">Satisfaction Rate</div>
        </div>
        <div class="col-12 col-sm-3 q-mb-md">
           <div class="text-h3 text-primary text-weight-bolder">{{ displayedStats.leads }}M+</div>
           <div class="text-grey-5 text-subtitle1">Leads Processed</div>
        </div>
        <div class="col-12 col-sm-3 q-mb-md">
           <div class="text-h3 text-white text-weight-bolder">24/7</div>
           <div class="text-grey-5 text-subtitle1">Support Available</div>
        </div>
      </div>
    </section>

    <!-- Features Section -->
    <section id="features" class="q-py-100 bg-black relative-position">
       <div class="container">
          <div class="text-center q-mb-xl">
             <div class="text-primary text-uppercase text-weight-bold tracking-widest q-mb-sm">Features</div>
             <h2 class="text-h3 text-weight-bold q-mb-md">Everything you need to <span class="text-primary">grow</span></h2>
             <p class="text-grey-5 max-w-600 mx-auto">From contact management to detailed analytics, we cover all bases.</p>
          </div>

          <div class="row q-col-gutter-xl">
             <!-- Feature 1 -->
             <div class="col-12 col-md-4">
                <q-card class="bg-dark-page no-shadow border-gray h-full feature-card">
                   <q-card-section class="q-pa-lg">
                      <div class="icon-box bg-red-1 q-pa-md rounded-borders inline-block q-mb-md">
                         <q-icon name="contacts" color="primary" size="32px" />
                      </div>
                      <div class="text-h5 text-weight-bold text-white q-mb-sm">Contact Management</div>
                      <p class="text-grey-5">Keep all your customer data in one centralized database. Access history, notes, and preferences instantly.</p>
                   </q-card-section>
                </q-card>
             </div>
             <!-- Feature 2 -->
             <div class="col-12 col-md-4">
                <q-card class="bg-dark-page no-shadow border-gray h-full feature-card">
                   <q-card-section class="q-pa-lg">
                      <div class="icon-box bg-red-1 q-pa-md rounded-borders inline-block q-mb-md">
                         <q-icon name="trending_up" color="primary" size="32px" />
                      </div>
                      <div class="text-h5 text-weight-bold text-white q-mb-sm">Sales Pipeline</div>
                      <p class="text-grey-5">Visualize your sales process. Drag and drop deals through stages and never miss an opportunity.</p>
                   </q-card-section>
                </q-card>
             </div>
             <!-- Feature 3 -->
             <div class="col-12 col-md-4">
                <q-card class="bg-dark-page no-shadow border-gray h-full feature-card">
                   <q-card-section class="q-pa-lg">
                      <div class="icon-box bg-red-1 q-pa-md rounded-borders inline-block q-mb-md">
                         <q-icon name="analytics" color="primary" size="32px" />
                      </div>
                      <div class="text-h5 text-weight-bold text-white q-mb-sm">Advanced Analytics</div>
                      <p class="text-grey-5">Get deep insights into your performance. Customizable dashboards and automated reports.</p>
                   </q-card-section>
                </q-card>
             </div>
          </div>
       </div>
    </section>

    <!-- Why Us Section (Alternating) -->
    <section class="q-py-100 bg-dark-page overflow-hidden">
       <div class="container">
          <!-- Row 1: Automation -->
          <div class="row items-center q-col-gutter-xl q-mb-xxl">
             <div class="col-12 col-md-6">
                <div class="text-primary text-weight-bold q-mb-sm text-uppercase tracking-widest text-subtitle2">Automation</div>
                <h3 class="text-h3 text-weight-bold q-mb-md leading-tight">Automate your <br><span class="text-white">busy work.</span></h3>
                <p class="text-grey-5 text-body1 q-mb-lg">
                   Stop doing repetitive tasks. Set up workflows to send emails, update fields, and notify team members automatically.
                </p>
                <div class="column q-gutter-md">
                   <div class="row items-center text-white bg-card-glass q-pa-sm rounded-borders" style="width: fit-content;">
                      <q-icon name="check_circle" color="primary" class="q-mr-md" size="24px"/> 
                      <div>
                        <div class="text-weight-bold">Email Sequences</div>
                        <div class="text-caption text-grey-5">Auto-followups</div>
                      </div>
                   </div>
                   <div class="row items-center text-white bg-card-glass q-pa-sm rounded-borders" style="width: fit-content;">
                      <q-icon name="check_circle" color="primary" class="q-mr-md" size="24px"/> 
                      <div>
                        <div class="text-weight-bold">Task Assignment</div>
                        <div class="text-caption text-grey-5">Never drop a lead</div>
                      </div>
                   </div>
                </div>
             </div>
             
             <!-- Automation Visual -->
             <div class="col-12 col-md-6">
                <div class="bg-glass glow-card rounded-xl q-pa-xl relative-position overflow-hidden flex flex-center" style="height: 400px;">
                    <!-- Workflow Nodes -->
                    <div class="column items-center full-width relative-position z-10">
                        <!-- Step 1 -->
                        <div class="bg-dark border-gray q-pa-md rounded-lg row items-center shadow-lg flow-node">
                           <q-icon name="person_add" color="green-5" size="24px" class="q-mr-sm"/>
                           <span class="text-white text-weight-medium">New Lead</span>
                        </div>
                        <!-- Line -->
                        <div class="bg-grey-8" style="width: 2px; height: 40px;"></div>
                        <!-- Step 2 -->
                        <div class="bg-dark border-gray q-pa-md rounded-lg row items-center shadow-lg flow-node">
                           <q-icon name="mail" color="blue-5" size="24px" class="q-mr-sm"/>
                           <span class="text-white text-weight-medium">Send Welcome Email</span>
                        </div>
                         <!-- Line -->
                        <div class="bg-grey-8" style="width: 2px; height: 40px;"></div>
                        <!-- Step 3 (Split) -->
                        <div class="row q-gutter-x-lg">
                           <div class="bg-dark border-gray q-pa-md rounded-lg row items-center shadow-lg flow-node">
                               <q-icon name="notifications" color="orange-5" size="20px" class="q-mr-sm"/>
                               <span class="text-white text-caption">Notify Sales</span>
                           </div>
                           <div class="bg-dark border-gray q-pa-md rounded-lg row items-center shadow-lg flow-node">
                               <q-icon name="update" color="purple-5" size="20px" class="q-mr-sm"/>
                               <span class="text-white text-caption">Update Status</span>
                           </div>
                        </div>
                    </div>
                    <!-- Background Glow -->
                     <div class="absolute-center bg-primary opacity-20" style="width: 200px; height: 200px; filter: blur(80px); border-radius: 50%;"></div>
                </div>
             </div>
          </div>

          <!-- Row 2: Security -->
          <div class="row items-center q-col-gutter-xl reverse-wrap q-mt-xl">
             <div class="col-12 col-md-6">
                <div class="bg-glass glow-card rounded-xl q-pa-xl text-center relative-position overflow-hidden flex flex-center" style="height: 400px;">
                    <!-- Shield Scanner Visual -->
                     <div class="relative-position z-10">
                       <div class="shield-container relative-position inline-block">
                           <q-icon name="shield" color="white" size="120px" />
                           <q-icon name="lock" color="primary" size="48px" class="absolute-center" />
                       </div>
                       <div class="scan-line"></div>
                       <div class="text-white q-mt-lg text-h6 text-weight-bold">
                           <span class="text-green-5">●</span> Encrypted
                       </div>
                    </div>
                     <!-- Background Grid -->
                    <div class="absolute-full opacity-10" style="background-image: radial-gradient(#333 1px, transparent 1px); background-size: 20px 20px;"></div>
                </div>
             </div>
             <div class="col-12 col-md-6">
                <div class="text-primary text-weight-bold q-mb-sm text-uppercase tracking-widest text-subtitle2">Security</div>
                <h3 class="text-h3 text-weight-bold q-mb-md leading-tight">Your data is <br><span class="text-white">safe with us.</span></h3>
                <p class="text-grey-5 text-body1 q-mb-lg">
                   Enterprise-grade security without the complexity. We prioritize your data with end-to-end encryption and regular backups.
                </p>
                <q-btn unelevated color="white" text-color="black" label="Learn about Security" icon-right="arrow_forward" no-caps class="text-weight-bold q-px-lg" />
             </div>
          </div>
       </div>
    </section>

    <!-- Testimonials Marquee -->
    <section class="q-py-100 bg-black overflow-hidden relative-position">
       <div class="container text-center q-mb-xl">
          <h2 class="text-h3 text-weight-bold">Trusted by <span class="text-primary">Industry Leaders</span></h2>
       </div>
       
       <!-- Marquee Container -->
       <div class="marquee-wrapper">
          <div class="marquee-content">
             <!-- Brand Items (Duplicated for smooth loop) -->
             <div class="brand-item">ACME Corp</div>
             <div class="brand-item">GlobalTech</div>
             <div class="brand-item">Nebula Systems</div>
             <div class="brand-item">Innovate Label</div>
             <div class="brand-item">Future Works</div>
             <div class="brand-item">Starlight Inc</div>
             <div class="brand-item">ACME Corp</div>
             <div class="brand-item">GlobalTech</div>
             <div class="brand-item">Nebula Systems</div>
             <div class="brand-item">Innovate Label</div>
          </div>
       </div>
       
       <div class="absolute-left full-height bg-gradient-left" style="width: 100px; z-index: 2;"></div>
       <div class="absolute-right full-height bg-gradient-right" style="width: 100px; z-index: 2;"></div>
    </section>

    <!-- CTA Footer -->
    <section class="q-py-100 bg-red-gradient text-center">
       <div class="container">
          <h2 class="text-h3 text-weight-bold text-white q-mb-md">Ready to transform your business?</h2>
          <p class="text-white text-h6 opacity-80 q-mb-xl">Join thousands of companies using ZeroCRM to grow better.</p>
          <q-btn 
            size="xl" 
            color="white" 
            text-color="primary" 
            label="Get Started for Free" 
            no-caps 
            class="text-weight-bold shadow-2"
          />
       </div>
    </section>

  </q-page>
</template>

<script setup>
import { ref, onMounted, onUnmounted, reactive } from 'vue'

const statsSection = ref(null)

const displayedStats = reactive({
  users: 0,
  satisfaction: 0,
  leads: 0
})

let observer = null

const animateValue = (key, start, end, duration) => {
  let startTimestamp = null;
  const step = (timestamp) => {
    if (!startTimestamp) startTimestamp = timestamp;
    const progress = Math.min((timestamp - startTimestamp) / duration, 1);
    
    // Easing function (easeOutQuad)
    const easeProgress = 1 - (1 - progress) * (1 - progress);
    
    displayedStats[key] = Math.floor(easeProgress * (end - start) + start);
    
    if (progress < 1) {
      window.requestAnimationFrame(step);
    } else {
        displayedStats[key] = end // Ensure it ends exactly on target
    }
  };
  window.requestAnimationFrame(step);
}

onMounted(() => {
  observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        // Start animation
        animateValue('users', 0, 10, 2000)
        animateValue('satisfaction', 0, 98, 2000)
        animateValue('leads', 0, 2, 2000) // 2M is small number, maybe too fast? let's keep it 
        
        // Stop observing once animated
        observer.unobserve(entry.target)
      }
    })
  }, { threshold: 0.5 })

  if (statsSection.value) {
    observer.observe(statsSection.value)
  }
})

onUnmounted(() => {
  if (observer) observer.disconnect()
})
</script>

<style scoped>
.font-inter {
  font-family: 'Inter', sans-serif;
}
.text-gradient {
  background: linear-gradient(to right, #ffffff, #ff5252);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
.bg-dark-page {
  background-color: #121212;
}
.bg-card {
   background-color: #1e1e1e;
}
.border-gray {
  border: 1px solid #333;
}
.border-red {
   border: 1px solid #D00000;
   box-shadow: 0 0 20px rgba(208, 0, 0, 0.2);
}
.border-y-dark {
   border-top: 1px solid #222;
   border-bottom: 1px solid #222;
}
.q-py-100 {
  padding-top: 100px;
  padding-bottom: 100px;
}
.max-w-700 {
  max-width: 700px;
}
.max-w-600 {
  max-width: 600px;
}
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding-left: 16px;
  padding-right: 16px;
}
.shadow-red {
  box-shadow: 0 4px 15px rgba(208, 0, 0, 0.4);
}
.bg-red-gradient {
  background: linear-gradient(135deg, #D00000 0%, #900000 100%);
}
.h-full {
   height: 100%;
}
.feature-card {
   transition: transform 0.3s ease, border-color 0.3s ease;
}
.feature-card:hover {
   transform: translateY(-5px);
   border-color: #D00000;
}
.icon-box.bg-red-1 {
   background: rgba(208, 0, 0, 0.1);
}
.min-h-screen { min-height: 100vh; }
.z-10 { z-index: 10; }
.leading-tight { line-height: 1.1; }
.mx-auto { margin-left: auto; margin-right: auto; }
.opacity-20 { opacity: 0.2; }
.opacity-50 { opacity: 0.5; }
.opacity-80 { opacity: 0.8; }
.tracking-widest { letter-spacing: 0.1em; }
.reverse-wrap { flex-wrap: wrap-reverse; }
.overflow-hidden { overflow: hidden; }

/* New Elegant Styles */
.bg-gradient-overlay {
  background: linear-gradient(to bottom, rgba(0,0,0,0.3) 0%, rgba(0,0,0,0.7) 60%, rgba(0,0,0,1) 100%);
}
.bg-glass {
  background: rgba(20, 20, 20, 0.6);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}
.bg-card-glass {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
}
.hover-scale {
  transition: transform 0.2s ease;
}
.hover-scale:hover {
  transform: scale(1.05);
}
.object-cover { object-fit: cover; }
.opacity-30 { opacity: 0.3; }
.opacity-40 { opacity: 0.4; }
.opacity-60 { opacity: 0.6; }
.bg-elegant-gradient {
  background: radial-gradient(circle at 50% 0%, #1a0505 0%, #000000 70%);
}

.glow-card {
   box-shadow: 0 0 40px rgba(0,0,0,0.5), inset 0 0 0 1px rgba(255,255,255,0.05);
   transition: all 0.5s ease;
}
.glow-card:hover {
   box-shadow: 0 0 60px rgba(208,0,0,0.1), inset 0 0 0 1px rgba(255,255,255,0.1);
}
.flow-node {
   position: relative;
   z-index: 2;
   transition: transform 0.3s ease;
}
.flow-node:hover {
   transform: translateY(-5px);
   border-color: #D00000;
}
.shield-container {
   filter: drop-shadow(0 0 15px rgba(208, 0, 0, 0.3));
}
.scan-line {
   position: absolute;
   top: 0;
   left: 0;
   width: 100%;
   height: 4px;
   background: #D00000;
   box-shadow: 0 0 10px #D00000;
   animation: scan 3s ease-in-out infinite;
   opacity: 0.5;
}
@keyframes scan {
   0% { top: 10%; opacity: 0; }
   10% { opacity: 1; }
   90% { opacity: 1; }
   100% { top: 90%; opacity: 0; }
}

/* Marquee Styles */
.marquee-wrapper {
   width: 100%;
   overflow: hidden;
   white-space: nowrap;
}
.marquee-content {
   display: inline-block;
   animation: marquee 20s linear infinite; /* Adjusted speed */
}
.brand-item {
   display: inline-block;
   font-size: 2rem;
   font-weight: bold;
   color: #555;
   margin: 0 40px;
   transition: color 0.3s;
   cursor: default;
}
.brand-item:hover {
   color: #fff;
}
@keyframes marquee {
   0% { transform: translateX(0); }
   100% { transform: translateX(-50%); } 
}
.bg-gradient-left {
   background: linear-gradient(to right, #000, transparent);
}
.bg-gradient-right {
   background: linear-gradient(to left, #000, transparent);
}
</style>
