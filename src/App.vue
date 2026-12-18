<script setup>
import { ref, watch, onMounted, onBeforeUnmount } from 'vue'
import { AnimatePresence, motion } from 'motion-v'

const menuOpen = ref(false)
const activeFaq = ref(0)
const sent = ref(false)
const modal = ref(null)
const form = ref({ name: '', email: '', company: '', message: '' })
const emblemReady = ref(false)
const emblemTarget = ref({ x: 0, y: 0 })
const selectedPartner = ref(null)
const partnersEntrance = ref(false)
const reducedMotion = ref(false)
const partnerStartY = ref(-240)

const nav = [
  ['Home', '#home'], ['About Us', '#about'], ['Our Services', '#services'],
  ['Why Choose Us', '#why-us'], ['FAQs', '#faqs'], ['Contact Us', '#contact']
]
const capabilities = ['GTM Development', 'Business Automation', 'Custom Platforms', 'Workflow Integrations']
const valueProps = [
  { icon: '✳', title: 'Built for Execution', body: 'We design, build, and implement practical business systems that teams rely on every day, helping streamline operations, improve productivity, and deliver measurable results.' },
  { icon: '◎', title: 'Sector Agnostic Expertise', body: 'From logistics and finance to healthcare, retail, and emerging industries, we tailor technology solutions to unique business challenges, processes, and growth objectives.' },
  { icon: '⌁', title: 'Technology Driven Growth', body: 'Leverage automation, scalable digital infrastructure, and intelligent integrations that improve efficiency, support expansion, and create a strong foundation for sustainable growth.' }
]
const services = [
  ['↗', 'GTM Development', 'Launch smarter with tailored GTM strategies, website development, automation systems, and scalable digital solutions that accelerate growth.'],
  ['⌘', 'Business Automation Systems', 'Streamline operations with intelligent workflows, automation tools, and integrated systems that reduce manual work and improve efficiency.'],
  ['▦', 'Custom Business Platforms', 'We build bespoke platforms and internal tools designed around your operational needs, customer journey, and long term scalability.'],
  ['▤', 'Data and Process Optimization', 'Transform disconnected workflows into efficient systems powered by data visibility, reporting, operational insights, and smarter decision making.'],
  ['⌘', 'CRM and Workflow Integrations', 'Connect your platforms, teams, and processes into one streamlined ecosystem that improves collaboration and performance.'],
  ['◇', 'Growth Infrastructure Solutions', 'Build scalable digital foundations that support business expansion, customer growth, operational efficiency, and long term success.']
]
const reasons = [
  ['Data Driven Development', 'Every solution is built around operational performance, scalability, and measurable business outcomes.'],
  ['Custom Built Solutions', 'No generic frameworks. Every system is designed specifically around your business model and goals.'],
  ['Cross Industry Experience', 'Our experience across multiple sectors allows us to solve problems with broader strategic insight and adaptable technology.'],
  ['Modern Technology Approach', 'We leverage modern tools, automation, integrations, and scalable architectures to future proof your business.'],
  ['Long Term Growth Focus', 'We do not just deliver projects. We build systems designed to support sustainable business growth over time.']
]
const faqs = [
  ['What industries do you work with?', 'We work across multiple industries including transportation and logistics, financial services, event management, technology, and growing businesses looking to modernize operations.'],
  ['Do you only provide consulting services?', 'No. We are heavily execution focused. We design, build, implement, and optimize systems that businesses actively use to improve operations and growth.'],
  ['Can your systems integrate with our current platforms?', 'Yes. We specialize in building solutions that integrate with existing CRMs, operational tools, databases, and third party platforms.'],
  ['Do you offer custom software development?', 'Absolutely. We build bespoke platforms, automation systems, internal tools, and scalable digital solutions tailored to your business.'],
  ['How do you approach new projects?', 'Every project starts with understanding your operational challenges, growth goals, and existing workflows. From there, we design and implement practical systems that create measurable impact.']
]
const brands = ['JAVALAVA', 'HYDROBOOST', 'CALM FURRY FRIENDS', 'LYALL PROPERTY', 'OBSIDIAN', 'SERUM 77']
const projects = [
  {
    name: 'JAVALAVA',
    image: '/img/JV.jpeg',
    layoutId: 'partner-javalava',
    description: 'Java Lava is a premium cold-brew liqueur born from the volcanic soils where the finest coffee on earth is grown. Every bottle carries the warmth of the tropics — and a spark of creativity meant to flow into everything you make'
  },
  {
    name: 'HYDROBOOST',
    image: '/img/HB.jpeg',
    layoutId: 'partner-hydroboost',
    description: 'Lemon lime gummies packed with electrolytes and adaptogens — built for pre-workout, intra-session, and recovery when bottles and scoops slow you down'
  },
  {
    name: 'CALM FURRY FRIENDS',
    image: '/img/CF.jpeg',
    layoutId: 'partner-calm-furry',
    description: "Helping all businesses in terms of planning, organizing, controlling and monitoring the organization's financial resources to achieve goals future."
  },
  {
    name: 'Lyall Property',
    image: '/img/LY.jpeg',
    layoutId: 'partner-lyall',
    description: 'For years, Lyall Property Care LLC has been the go to tree specialist in Woodstock and the surrounding Catskills region. Known for deep understanding of local arboriculture, a safety first approach, and immaculate cleanups, we treat every property like our own.'
  },
  {
    name: 'Obsidian',
    image: '/img/OBS.jpeg',
    layoutId: 'partner-obsidian',
    description: 'Moving beyond passive indexing. We capture alpha by mathematically pricing human emotion and structural market inefficiencies.'
  },
  {
    name: 'SERUM 77',
    image: '/img/SER.jpeg',
    layoutId: 'partner-serum',
    description: 'At Serum 72, we believe great skincare should be effective, simple, and science-backed. Formulated and manufactured by Native Ceuticals with high-quality ingredients — skincare you can trust, every day'
  }
]
let observer
let partnersObserver
let emblemFrame
let downwardUserScroll = false
let lastScrollY = 0
const closePartner = () => {
  selectedPartner.value = null
}
const openPartner = (project) => {
  selectedPartner.value = project
}
const handlePartnerKeydown = (event) => {
  if (event.key === 'PageDown' || event.key === 'ArrowDown' || event.key === ' ') {
    downwardUserScroll = true
  }
  if (event.key === 'Escape' && selectedPartner.value) closePartner()
}
const updatePartnerStartY = () => {
  partnerStartY.value = window.innerWidth < 520 ? -180 : -240
}
const handlePartnerWheel = (event) => {
  if (event.deltaY > 0) downwardUserScroll = true
}
const handlePartnerTouchMove = () => {
  downwardUserScroll = true
}
const triggerPartnersEntranceOnScroll = () => {
  const currentScrollY = window.scrollY
  if (currentScrollY > lastScrollY) downwardUserScroll = true
  lastScrollY = currentScrollY
  if (partnersEntrance.value) return
  const heading = document.querySelector('.brands-heading')
  if (!heading) return
  const rect = heading.getBoundingClientRect()
  if (downwardUserScroll && rect.top < window.innerHeight * 0.58 && rect.bottom > 80) {
    partnersEntrance.value = true
    partnersObserver?.disconnect()
  }
}
watch(selectedPartner, (partner) => {
  document.body.style.overflow = partner ? 'hidden' : ''
})
const updateEmblemTarget = () => {
  const heroArt = document.querySelector('.hero-art')
  if (!heroArt) return
  const rect = heroArt.getBoundingClientRect()
  emblemTarget.value = {
    x: rect.left + rect.width / 2 - document.documentElement.clientWidth / 2,
    y: rect.top + rect.height / 2 - window.innerHeight / 2
  }
}
const scrollTo = (id) => {
  menuOpen.value = false
  document.querySelector(id)?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}
const submitForm = () => {
  sent.value = true
  form.value = { name: '', email: '', company: '', message: '' }
}
onMounted(() => {
  updateEmblemTarget()
  lastScrollY = window.scrollY
  const motionQuery = window.matchMedia('(prefers-reduced-motion: reduce)')
  reducedMotion.value = motionQuery.matches
  partnerStartY.value = window.innerWidth < 520 ? -180 : -240
  emblemFrame = requestAnimationFrame(() => {
    emblemReady.value = true
  })
  window.addEventListener('resize', updateEmblemTarget)
  window.addEventListener('resize', updatePartnerStartY)
  window.addEventListener('keydown', handlePartnerKeydown)
  window.addEventListener('wheel', handlePartnerWheel, { passive: true })
  window.addEventListener('touchmove', handlePartnerTouchMove, { passive: true })
  window.addEventListener('scroll', triggerPartnersEntranceOnScroll, { passive: true })
  partnersObserver = new IntersectionObserver(entries => {
    const entry = entries[0]
    const rect = entry?.boundingClientRect
    const genuinelyVisible = rect && rect.top < window.innerHeight * 0.58 && rect.bottom > 80
    if (downwardUserScroll && entry?.isIntersecting && genuinelyVisible) {
      partnersEntrance.value = true
      partnersObserver.disconnect()
    }
  }, { threshold: 0.35, rootMargin: '0px 0px -12% 0px' })
  const partnersHeading = document.querySelector('.brands-heading')
  if (partnersHeading) partnersObserver.observe(partnersHeading)
  observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible')
        observer.unobserve(entry.target)
      }
    })
  }, { threshold: 0.12 })
  document.querySelectorAll('.reveal').forEach(el => observer.observe(el))
})
onBeforeUnmount(() => {
  observer?.disconnect()
  partnersObserver?.disconnect()
  window.removeEventListener('resize', updateEmblemTarget)
  window.removeEventListener('resize', updatePartnerStartY)
  window.removeEventListener('keydown', handlePartnerKeydown)
  window.removeEventListener('wheel', handlePartnerWheel)
  window.removeEventListener('touchmove', handlePartnerTouchMove)
  window.removeEventListener('scroll', triggerPartnersEntranceOnScroll)
  document.body.style.overflow = ''
  if (emblemFrame) cancelAnimationFrame(emblemFrame)
})
</script>

<template>
  <div class="site-shell" :class="{ 'emblem-ready': emblemReady }" :style="{ '--emblem-target-x': `${emblemTarget.x}px`, '--emblem-target-y': `${emblemTarget.y}px` }">
    <header class="site-header">
      <a class="brand header-brand" href="#home" aria-label="Alchemy Dev home" @click.prevent="scrollTo('#home')">
        <img class="header-emblem" src="/img/emblem.png" alt="" width="600" height="483">
        <img class="header-wordmark" src="/img/logo.jpeg" alt="Alchemy Dev" width="345" height="70">
      </a>
      <button class="menu-toggle" aria-label="Toggle navigation" :aria-expanded="menuOpen" @click="menuOpen = !menuOpen"><span></span><span></span></button>
      <nav :class="{ open: menuOpen }">
        <a v-for="(item, i) in nav" :key="item[0]" :href="item[1]" :class="{ active: i === 0 }" @click.prevent="scrollTo(item[1])">{{ item[0] }}</a>
      </nav>
      <a class="header-cta gradient-button" href="#contact" @click.prevent="scrollTo('#contact')">Let's Talk <span>↗</span></a>
    </header>

    <main>
      <section id="home" class="hero">
        <div class="hero-glow glow-one"></div><div class="hero-glow glow-two"></div>
        <div class="hero-art" aria-hidden="true">
          <div class="orbit orbit-a"></div><div class="orbit orbit-b"></div>
        </div>
        <div class="emblem-entrance" aria-hidden="true">
          <div class="emblem-travel">
            <div class="alchemy-emblem"><img src="/img/emblem.png" alt="" width="600" height="483"></div>
          </div>
        </div>
        <div class="hero-copy">
          <div class="eyebrow hero-intro"><b>BUSINESS</b><i>×</i><b>TECHNOLOGY</b><i>×</i><b>GROWTH</b></div>
          <h1 class="hero-title"><span>Built to</span><span class="gradient-text">Supercharge</span><span>Business</span><span class="gradient-text">Growth</span></h1>
          <p class="hero-description">We build bespoke business development systems that help companies scale faster, operate smarter, and unlock new revenue opportunities through technology driven execution.</p>
          <div class="hero-actions">
            <a class="gradient-button large" href="#contact" @click.prevent="scrollTo('#contact')">Build My Growth System <span>↗</span></a>
            <a class="ghost-button large" href="#contact" @click.prevent="scrollTo('#contact')">Let's Talk</a>
          </div>
          <div class="hero-stats">
            <div><strong>50+</strong><small>Projects Delivered</small></div><i></i>
            <div><strong>30+</strong><small>Happy Clients</small></div><i></i>
            <div><strong>5+</strong><small>Industries Served</small></div>
          </div>
        </div>
        <div class="capability-strip"><span v-for="item in capabilities" :key="item">{{ item }}</span></div>
      </section>

      <section class="value-section section-pad">
        <div class="section-kicker reveal"><span></span> WHAT WE DO</div>
        <div class="value-heading reveal"><h2>Smart Solutions For<br><em>Bold Business Growth.</em></h2><p>From GTM development and automation to custom operational tools, we create real solutions that move businesses forward, not just presentations and recommendations.</p></div>
        <div class="value-grid">
          <article v-for="(item, i) in valueProps" :key="item.title" class="value-card reveal" :style="{ '--delay': `${i * 100}ms` }" @click="modal = item">
            <div class="card-icon">{{ item.icon }}</div><h3>{{ item.title }}</h3><p>{{ item.body }}</p><button class="text-link" @click.stop="modal = item">Learn More <span>↗</span></button>
          </article>
        </div>
      </section>

      <section id="about" class="about-section section-pad">
        <div class="section-kicker reveal"><span></span> ABOUT US</div>
        <div class="about-grid">
          <div class="about-copy reveal"><h2>A Team of Creators,<br><em>Thinkers & Innovators.</em></h2>
            <p>We are a technology forward business development team focused on building scalable systems that solve real operational challenges. Unlike traditional consultants, we work alongside businesses to design, build, implement, and optimize the tools that drive measurable growth.</p>
            <p>Our expertise spans multiple industries including transportation and logistics, financial services, event management, and emerging sectors. Every solution is tailored around operational efficiency, automation, customer acquisition, and long term scalability.</p>
            <p>Whether you need a custom platform, a growth engine, workflow automation, or an end to end GTM strategy, we create systems that turn ambitious ideas into operational success.</p>
            <a class="text-link" href="#services" @click.prevent="scrollTo('#services')">Discover what we do <span>↗</span></a>
          </div>
          <div class="about-visual reveal"><div class="visual-frame"><div class="visual-sun"></div><div class="visual-grid"></div><img class="visual-emblem" src="/img/emblem.png" alt="" width="600" height="483"><div class="visual-caption"><b>BUILT TO MOVE BUSINESS FORWARD</b><span>Strategy · Technology · Execution</span></div></div><div class="floating-chip">✦ &nbsp; Ideas into impact</div></div>
        </div>
      </section>

      <section id="services" class="services-section section-pad">
        <div class="section-kicker reveal"><span></span> OUR SERVICES</div>
        <div class="services-intro reveal"><div><h2>Digital Solutions for<br><em>Modern Business Growth.</em></h2><p>We build technology driven business systems designed to help companies operate smarter, scale faster, and unlock new growth opportunities. From bespoke operational platforms and workflow automation to GTM development and scalable infrastructure, every solution is built around execution, efficiency, and measurable business impact.</p></div><div class="side-note">DISCOVER OUR<br><b>SUPERIOR SERVICES</b><span>We provide high-quality, reliable and efficient offerings that provide great value. Our services also vary widely depending on your industry & business.</span></div></div>
        <div class="service-grid">
          <article v-for="(service, i) in services" :key="service[1]" class="service-card reveal" :style="{ '--delay': `${i * 70}ms` }" @click="modal = { title: service[1], body: service[2], icon: service[0] }">
            <div class="service-top"><span class="service-icon">{{ service[0] }}</span><span class="service-arrow">↗</span></div><h3>{{ service[1] }}</h3><p>{{ service[2] }}</p>
          </article>
        </div>
        <div class="service-bottom reveal"><p>Give your business the systems it needs to grow. Consult for free or ask us about a service.</p><a class="gradient-button" href="#contact" @click.prevent="scrollTo('#contact')">Request Service <span>↗</span></a></div>
      </section>

      <section class="brands-section section-pad">
        <div class="section-kicker reveal"><span></span> SELECTED PARTNERS</div>
        <div class="brands-heading reveal"><h2>Some of the brands<br><em>we have worked with.</em></h2><p>A selection of brands we've had the pleasure of working with, building meaningful partnerships and delivering impactful digital solutions.</p></div>
        <div class="brand-cloud reveal"><span v-for="brand in brands" :key="brand">{{ brand }}</span></div>
        <div class="project-grid">
          <motion.div
            v-for="(project, i) in projects"
            :key="project.layoutId"
            class="project-card-slot"
            :initial="reducedMotion ? { opacity: 1, y: 0 } : { opacity: 0, y: partnerStartY }"
            :animate="partnersEntrance ? { opacity: 1, y: 0 } : (reducedMotion ? { opacity: 1, y: 0 } : { opacity: 0, y: partnerStartY })"
            :transition="reducedMotion
              ? { duration: 0.12 }
            : { type: 'spring', stiffness: 115, damping: 14, mass: 1.05, delay: 0.24 + i * 0.22 }"
          >
            <motion.button
              type="button"
              class="project-card"
              :aria-label="`View details for ${project.name}`"
              @click="openPartner(project)"
            >
              <div class="project-art">
                <motion.img
                  :layout-id="project.layoutId"
                  :src="project.image"
                  :alt="project.name"
                  class="partner-card-image"
                  :transition="{ type: 'spring', stiffness: 260, damping: 28 }"
                >
                </motion.img>
              </div>
              <div class="project-meta"><h3>{{ project.name }}</h3><span>View partner <b>↗</b></span></div>
            </motion.button>
          </motion.div>
        </div>
      </section>

      <section id="why-us" class="difference-section section-pad">
        <div class="section-kicker reveal"><span></span> WHY CHOOSE US</div>
        <div class="difference-heading reveal"><h2>What Makes Us Different?<br><em>We Build. We Execute. We Deliver.</em></h2><p>Most consultants stop at recommendations. We go further by building and implementing the systems that actually power growth.</p></div>
        <div class="difference-grid"><div class="reason-list">
          <article v-for="(reason, i) in reasons" :key="reason[0]" class="reason reveal" :style="{ '--delay': `${i * 70}ms` }"><span class="check">✓</span><div><h3>{{ reason[0] }}</h3><p>{{ reason[1] }}</p></div></article>
        </div><div class="focus-card reveal"><div class="focus-orbit"></div><img class="focus-core" src="/img/emblem.png" alt="" width="600" height="483"><span class="focus-label">EXECUTION IN FOCUS</span><p>Strategy is only the beginning.<br><b>Execution creates impact.</b></p></div></div>
      </section>

      <section class="impact-section section-pad">
        <div class="impact-copy reveal"><div class="section-kicker"><span></span> OUR IMPACT</div><h2>We Create Experiences<br><em>That Make An Impact.</em></h2><p>Every project is an opportunity to create meaningful change. We measure success by the momentum we help our clients build.</p><a class="text-link" href="#contact" @click.prevent="scrollTo('#contact')">View All Projects <span>↗</span></a></div>
        <div class="impact-stats"><div v-for="(stat, i) in [['50+','Projects Completed'],['30+','Happy Clients'],['5+','Years of Experience'],['98%','Client Satisfaction']]" :key="stat[1]" class="impact-stat reveal" :style="{ '--delay': `${i*90}ms` }"><strong>{{ stat[0] }}</strong><span>{{ stat[1] }}</span></div></div>
      </section>

      <section class="testimonial-section section-pad">
        <div class="section-kicker reveal"><span></span> TESTIMONIALS</div><div class="testimonial-card reveal"><div class="quote-mark">“</div><div><h2>What Our Clients<br><em>Say About Us.</em></h2><blockquote>"I don't know what to say. Alchemy Dev supercharged our product. I give them full credit for our exciting explosive growth!"</blockquote><div class="quote-author"><span>O</span><div><b>Owner of LogisX</b><small>Client Partner</small></div></div></div><div class="testimonial-orbit"></div></div>
      </section>

      <section id="contact" class="contact-section section-pad">
        <div class="section-kicker reveal"><span></span> CONTACT US</div><div class="contact-heading reveal"><h2>From Strategy to Execution,<br><em>We're Ready.</em></h2><p>Let's discuss what your business needs to move forward.</p></div>
        <div class="contact-grid">
          <div class="contact-details reveal"><h3>Let's start a conversation.</h3><p>Have a project in mind? Tell us about your business goals and we'll help you find the right next step.</p><div class="contact-item"><span>◷</span><div><small>WORK HOURS</small><b>Weekdays 09 am - 05 pm</b></div></div><div class="contact-item"><span>✉</span><div><small>EMAIL</small><a href="mailto:team@alchemydev.io">team@alchemydev.io</a></div></div><div class="contact-note">BUSINESS × TECHNOLOGY × GROWTH</div></div>
          <form class="contact-form reveal" @submit.prevent="submitForm"><h3>Leave your message.</h3><div class="form-row"><label>Your name<input v-model="form.name" required placeholder="Full name"></label><label>Email address<input v-model="form.email" type="email" required placeholder="you@company.com"></label></div><label>Company<input v-model="form.company" placeholder="Company name"></label><label>Your message<textarea v-model="form.message" required rows="5" placeholder="Tell us about your business and goals"></textarea></label><button class="gradient-button" type="submit">Send Message <span>↗</span></button><p v-if="sent" class="success-message">Thanks! Your message is ready. Connect this form to your preferred email or backend service to receive submissions.</p></form>
        </div>
      </section>

      <section id="faqs" class="faq-section section-pad">
        <div class="section-kicker reveal"><span></span> FREQUENTLY ASKED QUESTIONS</div><div class="faq-grid"><div class="faq-intro reveal"><h2>Clear Answers,<br><em>Quick Solutions.</em></h2><p>Helping you move forward with clarity and confidence.</p></div><div class="faq-list"><article v-for="(faq, i) in faqs" :key="faq[0]" class="faq-item reveal" :class="{ expanded: activeFaq === i }"><button @click="activeFaq = activeFaq === i ? -1 : i"><span>{{ faq[0] }}</span><b>{{ activeFaq === i ? '−' : '+' }}</b></button><div v-if="activeFaq === i" class="faq-answer">{{ faq[1] }}</div></article></div></div>
      </section>

      <section class="closing-section"><div class="closing-glow"></div><div class="section-kicker reveal"><span></span> YOUR NEXT CHAPTER STARTS HERE</div><h2 class="reveal">We Are Ready To Work With You.<br><em>Let's Build Something Great Together.</em></h2><p class="reveal">Modern businesses need more than advice. They need systems that drive growth, automate operations, and create competitive advantages. Let's build the infrastructure that moves your business forward.</p><a class="gradient-button large reveal" href="#contact" @click.prevent="scrollTo('#contact')">Get In Touch <span>↗</span></a></section>
    </main>

    <footer class="site-footer"><div class="footer-main"><div class="footer-brand"><a class="brand" href="#home"><img class="footer-brand-mark" src="/img/emblem.png" alt="" width="600" height="483"><span class="brand-name">ALCHEMY<span>DEV</span></span></a><p>Technology driven business solutions built to scale smarter, automate faster, and drive real growth.</p></div><div class="footer-column"><b>USEFUL LINKS</b><a v-for="item in nav.slice(1)" :key="item[0]" :href="item[1]" @click.prevent="scrollTo(item[1])">{{ item[0] }}</a></div><div class="footer-column"><b>LEGAL</b><a href="#contact">Privacy Policy</a><a href="#contact">Terms & Condition</a></div><div class="footer-column"><b>GET IN TOUCH</b><a href="mailto:team@alchemydev.io">team@alchemydev.io</a><b class="find-us">FIND US</b><div class="socials"><a href="#contact">f</a><a href="#contact">𝕏</a><a href="#contact">in</a><a href="#contact">▶</a></div></div></div><div class="footer-bottom"><span>© 2026 Alchemy Dev. All rights reserved.</span><a href="#home" @click.prevent="scrollTo('#home')">Back to top ↑</a></div></footer>

    <AnimatePresence>
      <motion.div
        v-if="selectedPartner"
        key="partner-detail"
        class="partner-detail-backdrop"
        :initial="{ opacity: 0 }"
        :animate="{ opacity: 1 }"
        :exit="{ opacity: 0 }"
        :transition="{ duration: 0.28 }"
        role="presentation"
        @click.self="closePartner"
      >
        <motion.article
          class="partner-detail"
          role="dialog"
          aria-modal="true"
          :aria-labelledby="`partner-title-${selectedPartner.layoutId}`"
          :initial="{ opacity: 0, scale: 0.96, y: 18 }"
          :animate="{ opacity: 1, scale: 1, y: 0 }"
          :exit="{ opacity: 0, scale: 0.98, y: 10 }"
          :transition="{ type: 'spring', stiffness: 260, damping: 28 }"
        >
          <button class="partner-detail-close" type="button" aria-label="Close partner details" @click="closePartner">
            <span aria-hidden="true">×</span>
          </button>
          <motion.img
            :layout-id="selectedPartner.layoutId"
            :src="selectedPartner.image"
            :alt="selectedPartner.name"
            class="partner-detail-image"
            :transition="{ type: 'spring', stiffness: 260, damping: 28 }"
          >
          </motion.img>
          <div class="partner-detail-copy">
            <div class="section-kicker"><span></span> SELECTED PARTNER</div>
            <h2 :id="`partner-title-${selectedPartner.layoutId}`">{{ selectedPartner.name }}</h2>
            <p>{{ selectedPartner.description }}</p>
          </div>
        </motion.article>
      </motion.div>
    </AnimatePresence>

    <Transition name="modal"><div v-if="modal" class="modal-backdrop" @click.self="modal = null"><div class="detail-modal"><button class="modal-close" @click="modal = null">×</button><span class="service-icon">{{ modal.icon || '✦' }}</span><h2>{{ modal.title }}</h2><p>{{ modal.body }}</p><a class="gradient-button" href="#contact" @click.prevent="modal = null; scrollTo('#contact')">Let's Talk <span>↗</span></a></div></div></Transition>
  </div>
</template>