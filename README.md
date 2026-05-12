
import React, { useState } from "react"; import { Globe, GraduationCap, Users, BookOpen, Star, PlayCircle, MessageCircle, Facebook, Mail, Phone, ArrowRight, Menu, X, ShieldCheck, Sparkles, } from "lucide-react";

const academy = { name: "Learn Quran Now", slogan: "Global Quran Academy For Modern Muslim Families", phone: "+201157424052", whatsapp: "201157424052", email: "fuadasabal124@gmail.com", facebook: "https://www.facebook.com/share/1FYudmCukv/", founder: "Ustadh Fuad Asabal", };

const translations = { en: { hero: "Master Quran Online With Professional Teachers", sub: "Premium Quran education platform with live one-on-one classes, memorization, Tajweed, and Noorani Qaida for students worldwide.", start: "Book Free Trial", watch: "Explore Academy", students: "Students Worldwide", teachers: "Certified Teachers", languages: "Languages Supported", features: "Why Students Choose Us", portal: "Student Portal", dashboard: "Smart Academy Dashboard", }, ar: { hero: "أتقن القرآن الكريم أونلاين مع معلمين محترفين", sub: "منصة قرآنية عالمية تقدم دروسًا مباشرة فردية في الحفظ والتجويد والقاعدة النورانية للطلاب حول العالم.", start: "احجز درسًا مجانيًا", watch: "استكشف الأكاديمية", students: "طلاب حول العالم", teachers: "معلمون معتمدون", languages: "اللغات المدعومة", features: "لماذا يختارنا الطلاب؟", portal: "بوابة الطالب", dashboard: "لوحة أكاديمية ذكية", }, };

export default function LearnQuranNowGlobal() { const [lang, setLang] = useState("en"); const [mobileMenu, setMobileMenu] = useState(false);

const t = translations[lang];

return ( <div className="min-h-screen bg-[#06140f] text-white overflow-hidden"> {/* Background Effects */} <div className="absolute inset-0 bg-[radial-gradient(circle_at_top,rgba(16,185,129,0.18),transparent_40%)]"></div> <div className="absolute top-0 left-0 w-full h-full opacity-20 bg-[linear-gradient(rgba(255,255,255,0.03)_1px,transparent_1px),linear-gradient(90deg,rgba(255,255,255,0.03)_1px,transparent_1px)] bg-[size:40px_40px]"></div>

{/* Navbar */}
  <header className="relative z-50 border-b border-white/10 backdrop-blur-xl bg-black/20">
    <div className="max-w-7xl mx-auto px-6 lg:px-10 h-24 flex items-center justify-between">
      <div className="flex items-center gap-4">
        <div className="w-14 h-14 rounded-2xl bg-gradient-to-br from-amber-300 to-emerald-500 flex items-center justify-center text-black font-black text-2xl shadow-2xl">
          Q
        </div>
        <div>
          <h1 className="text-2xl font-black tracking-tight">
            {academy.name}
          </h1>
          <p className="text-emerald-300 text-sm tracking-widest uppercase">
            Elite Quran Platform
          </p>
        </div>
      </div>

      <nav className="hidden lg:flex items-center gap-10 text-sm font-semibold">
        <a className="hover:text-emerald-300 transition">Home</a>
        <a className="hover:text-emerald-300 transition">Programs</a>
        <a className="hover:text-emerald-300 transition">Teachers</a>
        <a className="hover:text-emerald-300 transition">Student Portal</a>
        <a className="hover:text-emerald-300 transition">Contact</a>
      </nav>

      <div className="hidden lg:flex items-center gap-4">
        <button
          onClick={() => setLang(lang === "en" ? "ar" : "en")}
          className="flex items-center gap-2 border border-white/10 bg-white/5 hover:bg-white/10 px-4 py-2 rounded-2xl transition"
        >
          <Globe size={18} />
          {lang.toUpperCase()}
        </button>

        <a
          href={`https://wa.me/${academy.whatsapp}`}
          className="bg-gradient-to-r from-emerald-500 to-emerald-400 text-black font-bold px-6 py-3 rounded-2xl shadow-2xl hover:scale-105 transition-all"
        >
          Free Trial
        </a>
      </div>

      <button
        onClick={() => setMobileMenu(!mobileMenu)}
        className="lg:hidden"
      >
        {mobileMenu ? <X /> : <Menu />}
      </button>
    </div>
  </header>

  {/* Hero */}
  <section className="relative z-10 max-w-7xl mx-auto px-6 lg:px-10 pt-20 pb-24 grid lg:grid-cols-2 gap-20 items-center">
    <div>
      <div className="inline-flex items-center gap-2 bg-emerald-500/10 border border-emerald-500/20 text-emerald-300 px-5 py-2 rounded-full text-sm font-bold mb-8 backdrop-blur-lg">
        <Sparkles size={16} />
        Trusted Quran Academy Worldwide
      </div>

      <h2 className="text-5xl lg:text-7xl font-black leading-tight tracking-tight mb-8">
        {t.hero}
      </h2>

      <p className="text-xl text-gray-300 leading-relaxed max-w-2xl mb-10">
        {t.sub}
      </p>

      <div className="flex flex-wrap gap-5 mb-14">
        <a
          href={`https://wa.me/${academy.whatsapp}`}
          className="group bg-gradient-to-r from-amber-300 to-amber-400 text-black font-black px-8 py-5 rounded-3xl flex items-center gap-3 shadow-2xl hover:scale-105 transition-all"
        >
          {t.start}
          <ArrowRight className="group-hover:translate-x-1 transition" />
        </a>

        <button className="border border-white/10 bg-white/5 hover:bg-white/10 px-8 py-5 rounded-3xl flex items-center gap-3 font-bold backdrop-blur-xl transition-all">
          <PlayCircle />
          {t.watch}
        </button>
      </div>

      <div className="grid grid-cols-3 gap-6">
        <Stat number="10K+" label={t.students} />
        <Stat number="50+" label={t.teachers} />
        <Stat number="3" label={t.languages} />
      </div>
    </div>

    {/* Premium Dashboard Mockup */}
    <div className="relative">
      <div className="absolute inset-0 blur-3xl bg-emerald-500/20 rounded-full"></div>

      <div className="relative bg-white/5 border border-white/10 rounded-[2rem] backdrop-blur-2xl shadow-[0_20px_80px_rgba(0,0,0,0.5)] overflow-hidden">
        <div className="border-b border-white/10 p-6 flex items-center justify-between bg-white/5">
          <div>
            <h3 className="font-black text-2xl">
              {t.dashboard}
            </h3>
            <p className="text-emerald-300 text-sm mt-1">
              Powered by Learn Quran Now
            </p>
          </div>

          <div className="w-14 h-14 rounded-2xl bg-gradient-to-br from-emerald-400 to-emerald-600 flex items-center justify-center shadow-2xl">
            <GraduationCap />
          </div>
        </div>

        <div className="p-8 space-y-6">
          <DashboardCard
            icon={<Users className="text-blue-400" />}
            title="Students"
            value="1,250"
          />

          <DashboardCard
            icon={<BookOpen className="text-amber-400" />}
            title="Live Classes"
            value="320"
          />

          <DashboardCard
            icon={<ShieldCheck className="text-emerald-400" />}
            title="Success Rate"
            value="98%"
          />

          <div className="bg-gradient-to-r from-emerald-500 to-emerald-400 p-6 rounded-3xl text-black shadow-2xl">
            <div className="flex items-center justify-between">
              <div>
                <p className="font-bold opacity-80 text-sm uppercase">
                  Founder
                </p>
                <h4 className="text-2xl font-black mt-1">
                  {academy.founder}
                </h4>
              </div>

              <Star className="fill-black" />
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  {/* Features */}
  <section className="relative z-10 max-w-7xl mx-auto px-6 lg:px-10 pb-24">
    <div className="text-center mb-16">
      <p className="text-emerald-300 uppercase tracking-[0.3em] text-sm font-bold mb-5">
        Features
      </p>

      <h3 className="text-5xl font-black mb-6">
        {t.features}
      </h3>
    </div>

    <div className="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
      <FeatureCard
        icon={<BookOpen />}
        title="Live Quran Classes"
        desc="Interactive one-on-one sessions with expert teachers."
      />

      <FeatureCard
        icon={<Users />}
        title="Student Portal"
        desc="Track lessons, schedules, memorization, and progress."
      />

      <FeatureCard
        icon={<Globe />}
        title="Global Access"
        desc="Available worldwide in Arabic, English, and Oromo."
      />

      <FeatureCard
        icon={<Award />}
        title="Certified Teachers"
        desc="Qualified Quran instructors with teaching experience."
      />
    </div>
  </section>

  {/* Footer */}
  <footer className="border-t border-white/10 bg-black/30 backdrop-blur-2xl">
    <div className="max-w-7xl mx-auto px-6 lg:px-10 py-14 grid lg:grid-cols-3 gap-12">
      <div>
        <h4 className="text-2xl font-black mb-4">{academy.name}</h4>
        <p className="text-gray-400 leading-relaxed">
          Professional online Quran academy helping students worldwide master Quran recitation, memorization, and Islamic studies.
        </p>
      </div>

      <div>
        <h5 className="font-black text-lg mb-5">Contact</h5>
        <div className="space-y-4 text-gray-300">
          <a href={`mailto:${academy.email}`} className="flex items-center gap-3 hover:text-emerald-300 transition">
            <Mail size={18} />
            {academy.email}
          </a>

          <a href={`https://wa.me/${academy.whatsapp}`} className="flex items-center gap-3 hover:text-emerald-300 transition">
            <MessageCircle size={18} />
            +{academy.whatsapp}
          </a>

          <a href={academy.facebook} target="_blank" rel="noreferrer" className="flex items-center gap-3 hover:text-emerald-300 transition">
            <Facebook size={18} />
            Facebook Page
          </a>
        </div>
      </div>

      <div>
        <h5 className="font-black text-lg mb-5">Quick Access</h5>
        <div className="space-y-3 text-gray-300">
          <p>{t.portal}</p>
          <p>Online Classes</p>
          <p>Quran Memorization</p>
          <p>Tajweed Program</p>
        </div>
      </div>
    </div>
  </footer>
</div>

); }

function Stat({ number, label }) { return ( <div className="bg-white/5 border border-white/10 backdrop-blur-xl p-6 rounded-3xl hover:bg-white/10 transition-all"> <h4 className="text-4xl font-black text-emerald-300 mb-2"> {number} </h4> <p className="text-gray-400 text-sm font-semibold"> {label} </p> </div> ); }

function DashboardCard({ icon, title, value }) { return ( <div className="bg-white/5 border border-white/10 rounded-3xl p-6 flex items-center justify-between hover:bg-white/10 transition-all"> <div className="flex items-center gap-5"> <div className="w-14 h-14 rounded-2xl bg-black/30 flex items-center justify-center"> {icon} </div>

<div>
      <p className="text-gray-400 text-sm font-semibold uppercase">
        {title}
      </p>
      <h4 className="text-3xl font-black mt-1">
        {value}
      </h4>
    </div>
  </div>
</div>

); }

function FeatureCard({ icon, title, desc }) { return ( <div className="group bg-white/5 border border-white/10 backdrop-blur-xl p-8 rounded-[2rem] hover:-translate-y-2 hover:bg-white/10 transition-all duration-300 shadow-2xl"> <div className="w-16 h-16 rounded-2xl bg-gradient-to-br from-emerald-400 to-emerald-600 flex items-center justify-center mb-6 shadow-2xl group-hover:scale-110 transition-all"> {icon} </div>

<h4 className="text-2xl font-black mb-4">{title}</h4>

  <p className="text-gray-400 leading-relaxed">
    {desc}
  </p>
</div>

); }
