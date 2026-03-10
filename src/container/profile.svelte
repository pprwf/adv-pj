<script lang="ts">
  import { fade, fly } from 'svelte/transition';

  let { 
    firstName, lastName, nickname, 
    skills = { programming: [], frameworks: [], tools: [] }, 
    internships = [], 
    projects = [], 
    educations = [],
    isDark = false 
  } = $props();

  const scrollTo = (id: string) => {
    const el = document.getElementById(id);
    el?.scrollIntoView({ behavior: 'smooth' });
  };
</script>

<div class="min-h-screen font-sans pb-20 transition-colors duration-500 scroll-smooth
  {isDark ? 'bg-[#020617] text-white' : 'bg-blue-50 text-blue-950'}">
  
  <nav class="sticky top-0 z-40 border-b p-4 backdrop-blur-md transition-colors duration-500
    {isDark ? 'bg-[#020617]/90 border-blue-900' : 'bg-white/90 border-blue-100'}">
    <div class="max-w-5xl mx-auto flex justify-center gap-6 text-sm font-bold uppercase tracking-widest 
      {isDark ? 'text-blue-400' : 'text-blue-600'}">
      <button onclick={() => scrollTo('about')} class="hover:text-blue-300 transition-colors">About</button>
      <button onclick={() => scrollTo('skills')} class="hover:text-blue-300 transition-colors">Skills</button>
      <button onclick={() => scrollTo('experience')} class="hover:text-blue-300 transition-colors">Experience</button>
      <button onclick={() => scrollTo('projects')} class="hover:text-blue-300 transition-colors">Projects</button>
      <button onclick={() => scrollTo('education')} class="hover:text-blue-300 transition-colors">Education</button>
    </div>
  </nav>

  <div class="max-w-5xl mx-auto px-6 mt-20">
    <section id="about" class="mb-24 text-center scroll-mt-24" in:fade>
      <span class="uppercase tracking-[0.3em] text-[10px] opacity-60 {isDark ? 'text-blue-400' : 'text-blue-600'}">Portfolio Section</span>
      <h1 class="text-5xl md:text-8xl font-black uppercase mt-4 leading-tight">
        {firstName} <br/> <span class="{isDark ? 'text-blue-800' : 'text-blue-300'}">{lastName}</span>
      </h1>
      <p class="mt-6 text-2xl italic opacity-80">"{nickname}"</p>
    </section>

    <section id="skills" class="mb-32 scroll-mt-24">
      <div class="flex items-center gap-4 mb-10">
        <h3 class="text-xl font-bold border-l-4 pl-4 uppercase {isDark ? 'border-blue-500' : 'border-blue-900'}">Technical Skills</h3>
        <div class="h-[1px] flex-grow {isDark ? 'bg-blue-900' : 'bg-blue-200'}"></div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-12">
        <div>
          <h4 class="text-[10px] font-black uppercase tracking-[0.2em] mb-6 flex items-center gap-2 opacity-60">
            <span class="w-2 h-2 bg-blue-500 rounded-full"></span> Programming
          </h4>
          <div class="flex flex-wrap gap-2">
            {#each skills.programming || [] as item}
              <div class="px-4 py-2 rounded-xl border font-bold text-xs uppercase tracking-wider transition-all
                {isDark ? 'bg-blue-900/50 border-blue-800 hover:border-blue-400' : 'bg-white border-blue-100 shadow-sm hover:border-blue-400 hover:text-blue-700'}">
                {item}
              </div>
            {/each}
          </div>
        </div>

        <div>
          <h4 class="text-[10px] font-black uppercase tracking-[0.2em] mb-6 flex items-center gap-2 opacity-60">
            <span class="w-2 h-2 bg-cyan-500 rounded-full"></span> Frameworks
          </h4>
          <div class="flex flex-wrap gap-2">
            {#each skills.frameworks || [] as item}
              <div class="px-4 py-2 rounded-xl border font-bold text-xs uppercase tracking-wider transition-all
                {isDark ? 'bg-blue-900/50 border-blue-800 hover:border-cyan-400' : 'bg-white border-blue-100 shadow-sm hover:border-blue-400 hover:text-blue-700'}">
                {item}
              </div>
            {/each}
          </div>
        </div>

        <div>
          <h4 class="text-[10px] font-black uppercase tracking-[0.2em] mb-6 flex items-center gap-2 opacity-60">
            <span class="w-2 h-2 bg-indigo-500 rounded-full"></span> Tools
          </h4>
          <div class="flex flex-wrap gap-2">
            {#each skills.tools || [] as item}
              <div class="px-4 py-2 rounded-xl border font-bold text-xs uppercase tracking-wider transition-all
                {isDark ? 'bg-blue-900/50 border-blue-800 hover:border-indigo-400' : 'bg-white border-blue-100 shadow-sm hover:border-blue-400 hover:text-blue-700'}">
                {item}
              </div>
            {/each}
          </div>
        </div>
      </div>
    </section>

    <section id="experience" class="mb-32 scroll-mt-24">
      <div class="flex items-center gap-4 mb-12">
        <h3 class="text-3xl font-black uppercase">Work Experience</h3>
        <div class="h-[2px] flex-grow {isDark ? 'bg-blue-900' : 'bg-blue-200'}"></div>
        <span class="text-xs font-bold uppercase tracking-widest opacity-40">Internship</span>
      </div>

      <div class="space-y-6">
        {#each internships as exp}
          <div class="group relative p-8 md:p-12 rounded-[3rem] overflow-hidden transition-all hover:scale-[1.01] shadow-xl
            {isDark ? 'bg-blue-900/40 text-white border border-blue-800' : 'bg-[#0f172a] text-white'}">
            <div class="absolute top-0 right-0 p-12 opacity-10 group-hover:opacity-20 transition-opacity">
               <span class="text-9xl font-black italic uppercase leading-none">EXP</span>
            </div>

            <div class="relative z-10 flex flex-col md:flex-row md:items-center justify-between gap-6">
              <div>
                <span class="px-4 py-1 bg-blue-500/20 rounded-full text-[10px] font-bold uppercase tracking-widest text-blue-300">
                  {exp.period}
                </span>
                <h4 class="text-3xl md:text-5xl font-black uppercase mt-4 leading-tight">{exp.role}</h4>
                <p class="text-xl text-blue-400 mt-2 font-bold italic">@ {exp.company}</p>
              </div>
              <div class="max-w-md">
                <p class="text-blue-100 leading-relaxed opacity-80 border-l-2 border-blue-500/50 pl-6">
                  {exp.desc}
                </p>
              </div>
            </div>
          </div>
        {/each}
      </div>
    </section>

    <section id="projects" class="mb-32 scroll-mt-24">
      <h3 class="text-xl font-bold mb-10 border-l-4 pl-4 uppercase {isDark ? 'border-blue-400' : 'border-blue-900'}">Selected Projects</h3>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
        {#each projects as project}
          <div class="overflow-hidden border transition-all group rounded-[2.5rem]
            {isDark ? 'bg-blue-950/50 border-blue-900 hover:border-blue-700' : 'bg-white border-blue-100 shadow-sm hover:shadow-xl'}">
            <div class="aspect-video bg-blue-900/20 overflow-hidden">
               <img src={project.image} alt={project.title} class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700"/>
            </div>
            <div class="p-8">
              <h4 class="text-2xl font-black uppercase mb-4 leading-none">{project.title}</h4>
              <p class="mb-6 leading-relaxed text-sm opacity-70">{project.description}</p>
              <div class="flex flex-wrap gap-2">
                {#each project.tags as tag}
                  <span class="text-[9px] font-bold px-3 py-1 rounded-full uppercase tracking-tighter
                    {isDark ? 'bg-blue-900 text-blue-300' : 'bg-blue-50 text-blue-700'}">{tag}</span>
                {/each}
              </div>
            </div>
          </div>
        {/each}
      </div>
    </section>

    <section id="education" class="mb-10 scroll-mt-24">
      <h3 class="text-xl font-bold mb-10 border-l-4 pl-4 uppercase {isDark ? 'border-blue-400' : 'border-blue-900'}">Education</h3>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        {#each educations as edu}
          <div class="flex gap-6 items-center p-6 rounded-3xl border transition-all
            {isDark ? 'bg-blue-900/20 border-blue-900 hover:border-blue-700' : 'bg-white border-blue-100 shadow-sm hover:border-blue-300'}">
            <div class="w-16 h-16 shrink-0 rounded-2xl flex items-center justify-center text-2xl shadow-inner
              {isDark ? 'bg-blue-950' : 'bg-blue-50'}">🏫</div>
            <div>
              <h4 class="font-black uppercase text-base leading-tight">{edu.school}</h4>
              <p class="text-xs opacity-60 italic mt-1 font-medium">{edu.level}</p>
            </div>
          </div>
        {/each}
      </div>
    </section>
  </div>
</div>

