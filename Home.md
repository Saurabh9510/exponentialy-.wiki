      <nav className="hidden md:flex items-center gap-6 text-sm font-medium">
        <a href="#services" className="hover:text-indigo-600">Services</a>
        <a href="#work" className="hover:text-indigo-600">Case Studies</a>
        <a href="#pricing" className="hover:text-indigo-600">Pricing</a>
        <a href="#contact" className="text-white bg-indigo-600 px-4 py-2 rounded-lg hover:opacity-95">Get a Proposal</a>
      </nav>

      <div className="md:hidden">
        <button aria-label="open menu" className="p-2 rounded-md border">
          <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" d="M4 6h16M4 12h16M4 18h16"/></svg>
        </button>
      </div>
    </div>
  </header>

  <main>
    {/* HERO */}
    <section className="bg-white">
      <div className="max-w-7xl mx-auto px-6 py-20 lg:py-28 grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
        <div>
          <motion.h2
            initial={{ y: 10, opacity: 0 }}
            animate={{ y: 0, opacity: 1 }}
            transition={{ duration: 0.6 }}
            className="text-4xl sm:text-5xl font-extrabold leading-tight">
            Performance marketing that converts — measurable, scalable, predictable.
          </motion.h2>

          <p className="mt-6 text-gray-600 max-w-xl">We design data-driven campaigns across SEO, SEM, Social Advertising, and CRO to turn traffic into customers with clear, accountable ROAS.</p>

          <div className="mt-8 flex flex-wrap gap-3">
            <a href="#contact" className="inline-flex items-center gap-2 bg-indigo-600 text-white px-5 py-3 rounded-lg shadow hover:opacity-95">
              Get a Proposal
            </a>
            <a href="#work" className="inline-flex items-center gap-2 border px-4 py-3 rounded-lg">
              See Case Studies
            </a>
          </div>

          <ul className="mt-8 grid grid-cols-2 sm:grid-cols-4 gap-4 text-sm text-gray-600">
            <li className="flex items-center gap-2"><CheckCircle size={18} /> ROAS-focused</li>
            <li className="flex items-center gap-2"><CheckCircle size={18} /> Data-driven</li>
            <li className="flex items-center gap-2"><CheckCircle size={18} /> Cross-channel</li>
            <li className="flex items-center gap-2"><CheckCircle size={18} /> Transparent reporting</li>
          </ul>
        </div>

        <div className="relative">
          <div className="rounded-2xl bg-gradient-to-tr from-indigo-50 to-white p-8 shadow-lg">
            <div className="h-64 bg-gray-100 rounded-lg flex items-center justify-center text-gray-400">Hero Image / Dashboard Preview</div>
            <div className="mt-6 grid grid-cols-3 gap-3">
              <div className="p-3 bg-white rounded-lg shadow-sm">
                <p className="text-xs text-gray-500">CPA</p>
                <p className="text-xl font-semibold">₹450</p>
              </div>
              <div className="p-3 bg-white rounded-lg shadow-sm">
                <p className="text-xs text-gray-500">Monthly Leads</p>
                <p className="text-xl font-semibold">1.2k</p>
              </div>
              <div className="p-3 bg-white rounded-lg shadow-sm">
                <p className="text-xs text-gray-500">Avg. ROAS</p>
                <p className="text-xl font-semibold">3.2x</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    {/* SERVICES */}
    <section id="services" className="max-w-7xl mx-auto px-6 py-16">
      <div className="text-center">
        <h3 className="text-2xl font-bold">Services</h3>
        <p className="mt-2 text-gray-600">End-to-end performance marketing services to grow acquisition and revenue.</p>
      </div>

      <div className="mt-8 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <ServiceCard icon={<BarChart2 size={20} />} title="Search & SEM" desc="Search Ads, Shopping Ads, & Query-driven growth" />
        <ServiceCard icon={<Users size={20} />} title="Social Ads" desc="Facebook, Instagram, LinkedIn campaigns that scale" />
        <ServiceCard icon={<Briefcase size={20} />} title="SEO & Content" desc="Technical SEO, on-page, and content strategy for organic growth" />
        <ServiceCard icon={<Globe size={20} />} title="CRO & Analytics" desc="Landing page optimization and analytics-driven experiments" />
      </div>
    </section>

    {/* WORK / CASE STUDIES */}
    <section id="work" className="bg-white py-16">
      <div className="max-w-7xl mx-auto px-6">
        <div className="flex items-center justify-between">
          <div>
            <h3 className="text-2xl font-bold">Selected Case Studies</h3>
            <p className="text-gray-600 mt-1">Real clients. Measurable outcomes.</p>
          </div>
          <a href="/case-studies" className="text-sm text-indigo-600">View all</a>
        </div>

        <div className="mt-8 grid grid-cols-1 md:grid-cols-3 gap-6">
          <CaseStudyCard title="E‑commerce Growth" metric="+120% revenue" desc="Scaling Google Shopping + Facebook retargeting" />
          <CaseStudyCard title="B2B Lead Gen" metric="2.5x leads" desc="LinkedIn + Search funnel optimization" />
          <CaseStudyCard title="SaaS Trial Conversions" metric="+35% conversions" desc="Paid trials & lifecycle automation" />
        </div>
      </div>
    </section>

    {/* PRICING HINT */}
    <section id="pricing" className="max-w-7xl mx-auto px-6 py-16">
      <div className="text-center">
        <h3 className="text-2xl font-bold">Pricing</h3>
        <p className="mt-2 text-gray-600">Flexible plans — from performance pilots to fully managed growth programs.</p>
      </div>

      <div className="mt-8 grid grid-cols-1 md:grid-cols-3 gap-6">
        <PricingCard title="Pilot" price="₹50,000" bullets={["Small test budget", "1 channel", "Weekly reporting"]} />
        <PricingCard title="Growth" price="₹150,000" bullets={["Multi-channel", "Dedicated strategist", "Bi-weekly reporting"]} featured />
        <PricingCard title="Enterprise" price="Custom" bullets={["Full-funnel", "SLA & dedicated team", "Advanced attribution"]} />
      </div>
    </section>

    {/* CONTACT */}
    <section id="contact" className="bg-indigo-600 text-white py-16">
      <div className="max-w-7xl mx-auto px-6 grid grid-cols-1 lg:grid-cols-2 gap-8 items-center">
        <div>
          <h3 className="text-3xl font-bold">Ready to grow your revenue?</h3>
          <p className="mt-4 text-indigo-100">Tell us about your goals and we’ll propose a growth roadmap with clear KPIs and timelines.</p>

          <div className="mt-6 flex gap-4 items-center">
            <div className="flex items-center gap-3">
              <Phone size={18} />
              <div>
                <p className="text-sm">Call us</p>
                <p className="font-semibold">+91 98765 43210</p>
              </div>
            </div>

            <div className="flex items-center gap-3">
              <Mail size={18} />
              <div>
                <p className="text-sm">Email</p>
                <p className="font-semibold">hello@exponentialy.com</p>
              </div>
            </div>
          </div>
        </div>

        <form className="bg-white rounded-2xl p-6 text-gray-900 shadow-lg">
          <h4 className="text-lg font-semibold">Request Proposal</h4>
          <p className="text-sm text-gray-600 mt-1">Fill the form and we’ll get back within 24–48 hrs.</p>

          <div className="mt-4 grid grid-cols-1 sm:grid-cols-2 gap-3">
            <input className="border rounded-lg px-3 py-2" placeholder="Full name" />
            <input className="border rounded-lg px-3 py-2" placeholder="Company" />
            <input className="border rounded-lg px-3 py-2 col-span-1 sm:col-span-2" placeholder="Email" />
            <input className="border rounded-lg px-3 py-2 col-span-1 sm:col-span-2" placeholder="Phone" />
          </div>

          <textarea className="w-full mt-3 border rounded-lg p-3" rows={4} placeholder="Brief about your goals (budget, timelines, KPIs)" />

          <div className="mt-4 flex justify-end">
            <button type="submit" className="bg-indigo-600 text-white px-5 py-2 rounded-lg">Send Request</button>
          </div>
        </form>
      </div>
    </section>
  </main>

  <footer className="bg-white border-t mt-6">
    <div className="max-w-7xl mx-auto px-6 py-8 grid grid-cols-1 md:grid-cols-3 gap-6">
      <div>
        <h5 className="font-bold">Exponentialy</h5>
        <p className="text-sm text-gray-600 mt-2">Performance marketing agency focused on measurable growth and ROI.</p>
      </div>

      <div className="flex flex-col">
        <h6 className="font-semibold">Services</h6>
        <nav className="mt-2 text-sm text-gray-600 flex flex-col gap-1">
          <a>Search & SEM</a>
          <a>Social Ads</a>
          <a>SEO & Content</a>
          <a>CRO & Analytics</a>
        </nav>
      </div>

      <div>
        <h6 className="font-semibold">Contact</h6>
        <p className="text-sm text-gray-600 mt-2">hello@exponentialy.com</p>
        <p className="text-sm text-gray-600">+91 98765 43210</p>
        <p className="text-sm text-gray-600">Mumbai, India</p>
      </div>
    </div>

    <div className="text-center text-xs text-gray-400 py-4">© {new Date().getFullYear()} Exponentialy — Built with care.</div>
  </footer>
</div>