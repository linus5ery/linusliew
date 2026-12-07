<template>
  <div class="site">
    <nav class="nav">
      <div class="wrap">
        <a class="brand" href="#top">
          <img src="./assets/logo.png" alt="" />
          Linus Liew
        </a>
        <button class="menu-btn" @click="menuOpen = !menuOpen" :aria-expanded="menuOpen">Menu</button>
        <ul :class="{ open: menuOpen }">
          <li v-for="l in links" :key="l.id">
            <a :href="'#' + l.id" :class="{ active: activeId === l.id }" @click="menuOpen = false"><span>{{ l.label }}</span></a>
          </li>
        </ul>
      </div>
    </nav>

    <header class="hero" id="top">
      <div class="wrap">
        <div>
          <span class="eyebrow">Freelance developer · Web & Mobile</span>
          <h1>Hi, I'm Linus.<br>I build with <em class="typed">{{ typed }}<span class="caret" aria-hidden="true"></span></em></h1>
          <p class="lead">
            I turn ideas into clean, responsive web apps and mobile apps, and the scripts that keep them running.
            7+ years of experience, now freelancing full time.
          </p>
          <div class="actions">
            <a class="btn btn-primary" href="#contact">Hire me</a>
            <a class="btn btn-ghost" href="#services">See what I do</a>
          </div>
        </div>
        <div class="portrait-stage">
          <img class="portrait" src="./assets/profile_pic.jpg" alt="Linus Liew" />
          <div class="portrait-tag"><strong>Open for projects</strong>Freelancing and working remotely.</div>
        </div>
      </div>
    </header>

    <div class="strip">
      <div class="wrap">
        <div v-for="s in stats" :key="s.label"><b>{{ s.value }}</b><span>{{ s.label }}</span></div>
      </div>
    </div>

    <section class="block" id="services">
      <div class="wrap">
        <div class="head">
          <span class="eyebrow">What I do</span>
          <h2>From first sketch to live product</h2>
          <p>Pick one service or let me handle the whole build. Either way you get clear updates and code you can maintain.</p>
        </div>
        <div class="services">
          <div class="service" v-for="s in services" :key="s.title">
            <svg viewBox="0 0 40 40" aria-hidden="true">
              <polygon :points="s.shape" fill="var(--accent)" />
              <polygon :points="s.shape2" fill="var(--accent-deep)" />
            </svg>
            <h3>{{ s.title }}</h3>
            <p>{{ s.text }}</p>
          </div>
        </div>
      </div>
    </section>

    <section class="block" id="projects" style="padding-top:0">
      <div class="wrap">
        <div class="head">
          <span class="eyebrow">Projects</span>
          <h2>Guess Translate Word</h2>
          <p>An Android word game I built at my company for language learners. You see a word in another language and guess what it means. Try a round right here.</p>
        </div>

        <div class="product">
          <div class="product-intro">
            <img src="./assets/guess-logo.png" alt="Guess Translate Word app icon" />
            <h3>Guess Translate Word</h3>
            <p>Hello, 你好, apa khabar. Learn everyday words across languages one guess at a time.</p>
            <div class="chips">
              <span class="chip" v-for="c in ['English', '中文', 'Bahasa Melayu']" :key="c">{{ c }}</span>
            </div>
            <ul class="feature-list">
              <li>Short rounds that fit a coffee break</li>
              <li>Hints show the language and how to say it</li>
              <li>Track your streak as you learn</li>
            </ul>
            <p class="built-with">Android · Kotlin</p>
            <a class="play-badge" href="https://play.google.com/store/apps/details?id=com.linusliew.gtw" target="_blank" rel="noopener" aria-label="Available on Google Play">
              <svg viewBox="0 0 24 25" aria-hidden="true">
                <path fill="#00a0ff" d="M1.2.6 13.1 12.5 1.2 24.4c-.3-.3-.4-.7-.4-1.2V1.8c0-.5.1-.9.4-1.2Z" />
                <path fill="#00f076" d="M1.2.6c.5-.5 1.2-.5 2-.1l14 7.9-4.1 4.1Z" />
                <path fill="#ff3a44" d="m1.2 24.4 11.9-11.9 4.1 4.1-14 7.9c-.8.4-1.5.4-2-.1Z" />
                <path fill="#ffd500" d="m17.2 8.4 4.7 2.7c1.3.7 1.3 2.1 0 2.8l-4.7 2.7-4.1-4.1Z" />
              </svg>
              <span><small>Available on</small><b>Google Play</b></span>
            </a>
          </div>

          <div class="game">
            <div class="game-top">
              <span class="label">Try it · Round {{ round }} of {{ deck.length }}</span>
              <span class="score">Score {{ score }} · Streak {{ streak }}</span>
            </div>
            <template v-if="!finished">
              <div class="card-word">
                <small>{{ current.lang }}</small>
                <div class="word">{{ current.word }}</div>
                <div class="hint">{{ showHint ? 'Say it: ' + current.say : '' }}</div>
              </div>
              <div class="options">
                <button v-for="o in current.options" :key="o" class="opt" :class="optClass(o)" :disabled="picked !== null" @click="pick(o)">{{ o }}</button>
              </div>
              <div class="game-foot">
                <span class="feedback" aria-live="polite">{{ feedback }}</span>
                <button v-if="picked === null" class="btn btn-outline-light" @click="showHint = true">Show hint</button>
                <button v-else class="btn btn-light" @click="next">{{ round < deck.length ? 'Next word' : 'See result' }}</button>
              </div>
            </template>
            <template v-else>
              <div class="card-word">
                <small>Round complete</small>
                <div class="word">{{ score }} / {{ deck.length }}</div>
                <div class="hint">{{ score === deck.length ? 'Perfect score. Bravo!' : 'Nice work. Play again to beat it.' }}</div>
              </div>
              <div class="game-foot"><span></span><button class="btn btn-light" @click="restart">Play again</button></div>
            </template>
          </div>
        </div>
      </div>
    </section>

    <section v-for="g in pairGames" :key="g.id" class="block" :id="g.id" style="padding-top:0">
      <div class="wrap">
        <div class="head">
          <span class="eyebrow">Projects</span>
          <h2>{{ g.title }}</h2>
          <p>{{ g.summary }}</p>
        </div>

        <div class="product" :class="g.theme">
          <div class="product-intro">
            <img :src="g.logo" :alt="g.title + ' app icon'" />
            <h3>{{ g.title }}</h3>
            <p>{{ g.blurb }}</p>
            <div class="chips">
              <span class="chip" v-for="c in Object.keys(g.modes)" :key="c">{{ c }}</span>
            </div>
            <ul class="feature-list">
              <li v-for="f in g.features" :key="f">{{ f }}</li>
            </ul>
            <p class="built-with">Android · Kotlin</p>
            <a class="play-badge" :href="g.playUrl" target="_blank" rel="noopener" aria-label="Available on Google Play">
              <svg viewBox="0 0 24 25" aria-hidden="true">
                <path fill="#00a0ff" d="M1.2.6 13.1 12.5 1.2 24.4c-.3-.3-.4-.7-.4-1.2V1.8c0-.5.1-.9.4-1.2Z" />
                <path fill="#00f076" d="M1.2.6c.5-.5 1.2-.5 2-.1l14 7.9-4.1 4.1Z" />
                <path fill="#ff3a44" d="m1.2 24.4 11.9-11.9 4.1 4.1-14 7.9c-.8.4-1.5.4-2-.1Z" />
                <path fill="#ffd500" d="m17.2 8.4 4.7 2.7c1.3.7 1.3 2.1 0 2.8l-4.7 2.7-4.1-4.1Z" />
              </svg>
              <span><small>Available on</small><b>Google Play</b></span>
            </a>
          </div>

          <div class="game">
            <div class="game-top">
              <span class="label">Try it · Round {{ g.state.round }} of {{ g.state.deck.length }}</span>
              <span class="score">Score {{ g.state.score }} · Streak {{ g.state.streak }}</span>
            </div>
            <template v-if="!g.state.finished">
              <div class="card-word">
                <small>{{ pairQ(g).mode }} mode</small>
                <div class="word">{{ g.modes[pairQ(g).mode].question }}</div>
                <div class="hint">{{ g.state.showHint ? pairQ(g).hint : '' }}</div>
              </div>
              <div class="options pair-options">
                <button v-for="item in pairQ(g).options" :key="item.name" class="opt pair-opt" :class="pairOptClass(g, item)" :disabled="g.state.picked !== null" @click="pickPair(g, item)">
                  <img :src="item.img" alt="" />
                  <span>{{ item.name }}</span>
                </button>
              </div>
              <div class="game-foot">
                <span class="feedback" aria-live="polite">{{ g.state.feedback }}</span>
                <button v-if="g.state.picked === null" class="btn btn-outline-light" @click="g.state.showHint = true">Show hint</button>
                <button v-else class="btn btn-light" @click="nextPair(g)">{{ g.state.round < g.state.deck.length ? 'Next pair' : 'See result' }}</button>
              </div>
            </template>
            <template v-else>
              <div class="card-word">
                <small>Level complete</small>
                <div class="word">{{ g.state.score }} / {{ g.state.deck.length }}</div>
                <div class="hint">{{ g.state.score === g.state.deck.length ? g.perfect : 'Nice work. Play again to beat it.' }}</div>
              </div>
              <div class="game-foot"><span></span><button class="btn btn-light" @click="g.state = newPairGame(g)">Play again</button></div>
            </template>
          </div>
        </div>
      </div>
    </section>

    <section class="block" id="experience" style="padding-top:0">
      <div class="wrap">
        <div class="head">
          <span class="eyebrow">Work experience</span>
          <h2>Where I've been building</h2>
        </div>
        <ol class="timeline">
          <li class="job" v-for="job in workExperience" :key="job.company + job.period">
            <span class="job-period">{{ job.period }}</span>
            <div>
              <h3>{{ job.role }}</h3>
              <p class="job-company">{{ job.company }}</p>
              <ul>
                <li v-for="point in job.points" :key="point">{{ point }}</li>
              </ul>
            </div>
          </li>
        </ol>
      </div>
    </section>

    <section class="block" id="about" style="padding-top:0">
      <div class="wrap about">
        <div>
          <div class="head" style="margin-bottom:24px">
            <span class="eyebrow">About me</span>
            <h2>A developer who likes the web best</h2>
          </div>
          <p>
            Hey there! I have 7+ years of experience as a developer and I love discovering new technologies,
            especially in software. I switched to freelance and work through Upwork, so feel free to reach out about any exciting project.
          </p>
          <p>
            My main languages are Python, PHP and Vue. I prefer web over native apps because the web offers so many
            possibilities, and responsive design means one product works on every screen.
          </p>
        </div>
        <div class="values">
          <div class="value" v-for="v in values" :key="v.mark">
            <span class="mark">{{ v.mark }}</span>
            <div><h3>{{ v.title }}</h3><p>{{ v.text }}</p></div>
          </div>
        </div>
      </div>
    </section>

    <section class="block contact" id="contact">
      <div class="wrap contact-grid">
        <div class="head">
          <span class="eyebrow">Contact</span>
          <h2>Have a project in mind?</h2>
          <p>Reach out through any of these channels and I'll get back to you as soon as possible.</p>
        </div>
        <!-- TODO: replace with your real contact details -->
        <div class="contact-list">
          <a class="contact-item" v-for="c in contacts" :key="c.label" :href="c.href" target="_blank" rel="noopener">
            <span>
              <small>{{ c.label }}</small>
              {{ c.value }}
            </span>
            <span class="arrow" aria-hidden="true">→</span>
          </a>
        </div>
      </div>
    </section>

    <footer>
      <div class="wrap">
        <span>© {{ year }} Linus Liew. All rights reserved.</span>
        <span>Freelance developer · Python, PHP & Vue</span>
      </div>
    </footer>

    <div ref="cursor" class="cursor" aria-hidden="true"></div>
  </div>
</template>

<script>
// Word list for the Guess Translate Word demo (same as the AY-Tech site).
const WORDS = [
  { word: '你好', lang: 'Chinese', say: 'nǐ hǎo', answer: 'Hello', pool: ['Goodbye', 'Thank you', 'Friend'] },
  { word: 'Apa khabar', lang: 'Malay', say: 'AH-pah KAH-bar', answer: 'How are you?', pool: ['Where are you?', 'What time is it?', 'Excuse me'] },
  { word: 'Terima kasih', lang: 'Malay', say: 'teh-REE-mah KAH-see', answer: 'Thank you', pool: ['Welcome', 'Hello', 'Yes'] },
  { word: '谢谢', lang: 'Chinese', say: 'xiè xie', answer: 'Thank you', pool: ["You're welcome", 'Good morning', 'Water'] },
  { word: '朋友', lang: 'Chinese', say: 'péng you', answer: 'Friend', pool: ['Family', 'Teacher', 'Book'] },
];
const shuffle = (a) => {
  const b = a.slice();
  for (let i = b.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [b[i], b[j]] = [b[j], b[i]];
  }
  return b;
};
// Picks 5 random words and shuffles each word's answer options.
const buildDeck = () => shuffle(WORDS).slice(0, 5).map((w) => ({ ...w, options: shuffle([w.answer, ...w.pool]) }));

// "Pick the better one" demos for Guess Better Food and Guess Better Animal.
// Images come from the gbfandroid and gbaandroid apps; `better` is the correct pick for the pair's mode.
const food = (name, file) => ({ name, img: require('./assets/gbf/' + file + '.webp') });
const animal = (name, file) => ({ name, img: require('./assets/gba/' + file + '.webp') });
const PAIR_GAMES = [
  {
    id: 'gbf',
    title: 'Guess Better Food',
    theme: 'product-food',
    logo: require('./assets/gbf-logo.png'),
    playUrl: 'https://play.google.com/store/apps/details?id=com.linusliew.gbf',
    noun: 'food',
    summary: 'An Android food game I built. Two foods appear and you pick the better one: healthier, more delicious or more energy. Try a round right here.',
    blurb: 'Broccoli or donut? Banana or cucumber? Learn what is on your plate one choice at a time.',
    features: ['Three modes with hundreds of levels', 'Green is correct and red is wrong', 'Climb the leaderboard and play offline'],
    perfect: 'Perfect plate. Bravo!',
    modes: {
      Healthy: { question: 'Which is healthier?', result: 'is healthier than' },
      Delicious: { question: 'Which is tastier?', result: 'is more delicious than' },
      Energy: { question: 'Which gives more energy?', result: 'gives more energy than' },
    },
    pairs: [
      { mode: 'Healthy', better: food('Broccoli', 'broccoli'), worse: food('Donut', 'donut'), hint: 'One is full of fibre and vitamin C.' },
      { mode: 'Healthy', better: food('Apple', 'apple'), worse: food('Cookie', 'cookie'), hint: 'One a day keeps the doctor away.' },
      { mode: 'Healthy', better: food('Salmon', 'salmon'), worse: food('Bacon', 'bacon'), hint: 'Look for omega-3, not processed fat.' },
      { mode: 'Healthy', better: food('Yogurt', 'yogurt'), worse: food('Ice cream', 'icecream'), hint: 'Both are dairy, one has far less sugar.' },
      { mode: 'Healthy', better: food('Oats', 'oatsbowl'), worse: food('Sugar cubes', 'sugarcubes'), hint: 'Whole grains beat empty calories.' },
      { mode: 'Delicious', better: food('Strawberry', 'strawberry'), worse: food('Lemon', 'lemon'), hint: 'Sweet beats sour on its own.' },
      { mode: 'Delicious', better: food('Popcorn', 'popcorn'), worse: food('Barley', 'barley'), hint: 'Think movie night snack.' },
      { mode: 'Energy', better: food('Banana', 'banana'), worse: food('Cucumber', 'cucumber'), hint: 'Athletes love this one mid-race.' },
      { mode: 'Energy', better: food('Peanut butter', 'peanutbutter'), worse: food('Spinach', 'spinach'), hint: 'Healthy fats pack the most calories.' },
      { mode: 'Energy', better: food('Pasta', 'pasta'), worse: food('Tomato', 'tomato'), hint: 'Carbs are the body’s quick fuel.' },
    ],
  },
  {
    id: 'gba',
    title: 'Guess Better Animal',
    theme: 'product-animal',
    logo: require('./assets/gba-logo.png'),
    playUrl: 'https://play.google.com/store/apps/details?id=com.linusliew.gba',
    noun: 'animal',
    summary: 'An Android animal game I built. Two animals appear and you pick the better one: stronger, bigger or longer-lived. Try a round right here.',
    blurb: 'Lion or cat? Whale or shark? Learn fun animal facts one choice at a time.',
    features: ['Three modes with hundreds of levels', 'Green is correct and red is wrong', 'Climb the leaderboard and play offline'],
    perfect: 'Top of the food chain. Bravo!',
    modes: {
      Strong: { question: 'Which is stronger?', result: 'is stronger than' },
      Size: { question: 'Which is bigger?', result: 'is bigger than' },
      Age: { question: 'Which lives longer?', result: 'lives longer than' },
    },
    pairs: [
      { mode: 'Strong', better: animal('Elephant', 'elephant'), worse: animal('Rabbit', 'rabbit'), hint: 'One can lift a log with its trunk.' },
      { mode: 'Strong', better: animal('Lion', 'lion'), worse: animal('Cat', 'cat'), hint: 'Same family, very different weight class.' },
      { mode: 'Strong', better: animal('Bear', 'bear'), worse: animal('Sheep', 'sheep'), hint: 'One can flip boulders looking for food.' },
      { mode: 'Strong', better: animal('Crocodile', 'crocodile'), worse: animal('Lizard', 'lizard'), hint: 'Think of the strongest bite on Earth.' },
      { mode: 'Size', better: animal('Whale', 'whale'), worse: animal('Shark', 'shark'), hint: 'The biggest animal that has ever lived.' },
      { mode: 'Size', better: animal('Ostrich', 'ostrich'), worse: animal('Sparrow', 'sparrow'), hint: 'The largest bird is too heavy to fly.' },
      { mode: 'Size', better: animal('Horse', 'horse'), worse: animal('Goat', 'goat'), hint: 'Tall enough to ride.' },
      { mode: 'Age', better: animal('Tortoise', 'tortoise'), worse: animal('Dog', 'dog'), hint: 'Some live past 150 years.' },
      { mode: 'Age', better: animal('Parrot', 'parrot'), worse: animal('Hummingbird', 'hummingbird'), hint: 'Some pets outlive their owners.' },
      { mode: 'Age', better: animal('Tuatara', 'tuatara'), worse: animal('Gecko', 'gecko'), hint: 'A living fossil that can pass 100.' },
    ],
  },
];
// Picks 5 random pairs and shuffles which side each item shows on.
const newPairGame = (g) => ({
  deck: shuffle(g.pairs).slice(0, 5).map((q) => ({ ...q, options: shuffle([q.better, q.worse]) })),
  round: 1, score: 0, streak: 0, picked: null, showHint: false, finished: false,
  feedback: 'Pick the better ' + g.noun + '.',
});

export default {
  name: 'App',
  data() {
    return {
      menuOpen: false,
      activeId: '',
      year: new Date().getFullYear(),
      roles: ['Python', 'PHP', 'Vue'],
      typed: '',
      links: [
        { id: 'services', label: 'Services' },
        { id: 'projects', label: 'Projects' },
        { id: 'experience', label: 'Experience' },
        { id: 'about', label: 'About' },
        { id: 'contact', label: 'Contact' },
      ],
      stats: [
        { value: '7+', label: 'Years of experience' },
        { value: 'Python', label: 'Plus PHP & Vue' },
        { value: 'Platform', label: 'Web and Mobile' },
        { value: 'Remote', label: 'Working worldwide' },
      ],
      services: [
        { title: 'Web development', text: 'Responsive websites and web apps built with Vue, from landing pages to full single-page applications.', shape: '4,8 36,8 36,16 4,16', shape2: '4,22 26,22 26,32 4,32' },
        { title: 'Backend & APIs', text: 'REST APIs and server-side logic in Python and PHP, including database design and third-party integrations.', shape: '4,4 18,4 18,18 4,18', shape2: '22,22 36,22 36,36 22,36' },
        { title: 'Automation & scripting', text: 'Python scripts that automate repetitive tasks, scrape and process data, or glue your tools together.', shape: '4,36 20,4 26,4 12,36', shape2: '20,36 30,14 36,36' },
        { title: 'Maintenance & fixes', text: 'Fixing bugs, improving performance and adding features to your existing Python, PHP or Vue codebase.', shape: '20,4 36,20 20,36 4,20', shape2: '20,12 28,20 20,28 12,20' },
      ],
      workExperience: [
        {
          period: 'Sep 2026 – Present',
          role: 'Founder',
          company: 'Linus Liew',
          points: [
            'Building fluent, complete and lag-free mobile apps and websites.',
            'Using less AI during development and thinking outside the box to build complete systems.',
            'Focused on unique products for Southeast Asia and worldwide markets, connecting users across countries.',
          ],
        },
        {
          period: 'Sep 2023 – Nov 2025',
          role: 'Full Stack Developer',
          company: 'BeED · Full-time · Subang Jaya, Selangor (Hybrid)',
          points: [
            'Built Curriculum Builder, Gradebook, Admin Panel and Nexus with the latest Angular forms and components, including Signals.',
            'Implemented SEO for better searchability and SSR for more secure rendering in Angular.',
            'Restructured Angular classes, HTML, CSS and TypeScript across 100+ code files for a tidier codebase.',
            'Migrated the ASP.NET file storage system from AWS S3 to local storage.',
            'Increased the image upload limit from 1MB to 5MB in Node.js.',
            'Converted most of the native MySQL code into raw queries in Node.js, making it easier to switch database services.',
            'Built 20+ new APIs for the revamped Admin Panel with response times under 300 ms in Node.js.',
            'Updated Node.js packages to be compatible with Docker builds.',
            'Worked with my supervisor and all team leads to meet project goals and timelines.',
            'Technologies: Angular 7 & 13, Node.js 10 & 14, TypeScript, ASP.NET, Redis, RabbitMQ, Docker, MSSQL, MySQL.',
          ],
        },
        {
          period: 'May 2022 – Jun 2023',
          role: 'Frontend Developer',
          company: 'UP DevLabs · Full-time · Bangsar South (On-site)',
          points: [
            'Developed and maintained a high-traffic e-gaming website mixing Vue 2 and Vue 3 components, working on most browsers including Safari.',
            'Applied theme changes to an e-gaming app using mixins, merging at least 5 codebases into 1 in uni-app with cross-platform support for Android, iOS and web.',
            'Worked with QA engineers and the QA team lead to keep the website and app error-free, smooth and consistent for users.',
            'Technologies: Vue 2 & 3, uni-app.',
          ],
        },
        {
          period: 'May 2021 – Apr 2022',
          role: 'Software Engineer',
          company: 'HOMIEE Malaysia · Full-time · Subang Jaya, Selangor (On-site)',
          points: [
            'Refined a rental property website and app with modern full-stack technology and responsive design, including listing search, listing management and built-in SEO.',
            'Helped launch the website and app, keeping one UI design language across Angular and React Native and using Redis to keep booking transactions stable.',
            'Joined daily Agile stand-ups to discuss user stories and tasks, sharing ideas and time estimates for each task.',
            'Technologies: Angular, Node.js, React Native, GraphQL, MongoDB, Redis.',
          ],
        },
        {
          period: 'Aug 2019 – Mar 2021',
          role: 'Java Developer',
          company: 'Confidential · Full-time · Petaling Jaya, Selangor',
          points: [
            'Enhanced and fixed the e-Cover website, the backbone of the insurance platform used by Tokio Marine, Chubb and MPI Generali.',
            'Checked the password encryption feature connected to the Tokio Marine HQ manual system.',
            'Adjusted Motor tariff rates and ensured correct calculations for the Tokio Marine website.',
            'Built the SecureHome website for Tokio Marine through 3 to 5 full-featured revisions, making the most of JavaScript and jQuery.',
            'Improved the Admin Panel system across 100+ code files by updating JSP servlets with no issues during the platform change.',
            'Implemented a new policy issuance process with identity verification, improved backend logic and built the Nomination feature for the MPI Generali website.',
            'Technologies: Java, JSP, J2EE, JavaScript, jQuery.',
          ],
        },
        {
          period: 'Jan 2017 – May 2017',
          role: 'Software Engineer Intern',
          company: 'Nettium Sdn Bhd · Internship · Kuala Lumpur',
          points: [
            'Supported the development and maintenance of a real-time e-gaming website built on ASP.NET.',
            'Created test cases and submitted them to QA for validation, learning the end-to-end workflow of running a real-time website.',
            'Gained practical full-stack experience and a stronger understanding of web development.',
            'Technologies: ASP.NET, MSSQL.',
          ],
        },
      ],
      values: [
        { mark: '01', title: 'Listen first', text: 'Understand the problem before writing a line of code.' },
        { mark: '02', title: 'Ship often', text: 'Small, working releases so you see progress every week.' },
        { mark: '03', title: 'Leave it clean', text: 'Readable, documented code that is easy to hand over.' },
      ],
      // Guess Translate Word demo state
      deck: buildDeck(),
      round: 1,
      score: 0,
      streak: 0,
      picked: null,
      showHint: false,
      feedback: 'Pick the meaning.',
      finished: false,
      // Guess Better Food / Guess Better Animal demo state
      pairGames: PAIR_GAMES.map((g) => ({ ...g, state: newPairGame(g) })),
      contacts: [
        { label: 'Email', value: 'jlinuskl2@gmail.com', href: 'mailto:jlinuskl2@gmail.com' },
        { label: 'GitHub', value: 'github.com/linus5ery', href: 'https://github.com/linus5ery' },
        { label: 'LinkedIn', value: 'linkedin.com/in/linusliewkaile', href: 'https://www.linkedin.com/in/linusliewkaile' }, 
        { label: 'TikTok', value: 'tiktok.com/linus5ery1', href: 'https://www.tiktok.com/@linus5ery1' },
      ],
    };
  },
  computed: {
    current() {
      return this.deck[this.round - 1];
    },
  },
  created() {
    document.title = 'Linus Liew';
  },
  mounted() {
    this.startTyping();
    this.watchSections();
    this.startCursor();
  },
  beforeUnmount() {
    clearTimeout(this.typeTimer);
    if (this.observer) this.observer.disconnect();
    if (this.stopCursor) this.stopCursor();
  },
  methods: {
    // Custom mint circle cursor that blurs whatever sits under it (mouse / trackpad only).
    // Custom mint circle cursor that blurs whatever sits under it, plus a torchlight
    // glow on the card under the pointer (mouse / trackpad only).
    // Lightweight: one rAF per frame at most, and only the lit cards get touched.
    startCursor() {
      if (!window.matchMedia('(hover: hover) and (pointer: fine)').matches) return;
      const el = this.$refs.cursor;
      const root = document.documentElement;
      root.classList.add('has-cursor');
      // Cards get a glow behind their content; headings and intro text light up letter by letter.
      const TORCH = '.service, .value, .job, .contact-item, .product, .opt, .strip .wrap > div, .hero h1, .hero .typed, .hero .lead, .eyebrow, .head h2, .head p';
      let x = 0;
      let y = 0;
      let target = null;
      let lit = [];
      let frame = 0;
      const render = () => {
        frame = 0;
        el.style.transform = `translate(${x}px, ${y}px)`;
        // Light the card under the pointer and any card it sits inside (e.g. an option inside a game).
        const next = [];
        for (let n = target && target.closest(TORCH); n; n = n.parentElement && n.parentElement.closest(TORCH)) next.push(n);
        lit.forEach((n) => { if (!next.includes(n)) n.classList.remove('torch-on'); });
        next.forEach((n) => {
          const r = n.getBoundingClientRect();
          n.style.setProperty('--tx', `${x - r.left}px`);
          n.style.setProperty('--ty', `${y - r.top}px`);
          n.classList.add('torch-on');
        });
        lit = next;
      };
      const queue = () => { if (!frame) frame = requestAnimationFrame(render); };
      const move = (e) => {
        x = e.clientX;
        y = e.clientY;
        target = e.target;
        el.classList.add('visible');
        queue();
      };
      // Scrolling moves cards under a still pointer, so re-check what is under it.
      const scroll = () => {
        if (!el.classList.contains('visible')) return;
        target = document.elementFromPoint(x, y);
        queue();
      };
      const hide = () => {
        el.classList.remove('visible');
        target = null;
        queue();
      };
      const down = () => el.classList.add('pressed');
      const up = () => el.classList.remove('pressed');
      window.addEventListener('mousemove', move, { passive: true });
      window.addEventListener('scroll', scroll, { passive: true });
      document.addEventListener('mouseleave', hide);
      window.addEventListener('mousedown', down);
      window.addEventListener('mouseup', up);
      this.stopCursor = () => {
        cancelAnimationFrame(frame);
        root.classList.remove('has-cursor');
        lit.forEach((n) => n.classList.remove('torch-on'));
        window.removeEventListener('mousemove', move);
        window.removeEventListener('scroll', scroll);
        document.removeEventListener('mouseleave', hide);
        window.removeEventListener('mousedown', down);
        window.removeEventListener('mouseup', up);
      };
    },
    pick(o) {
      this.picked = o;
      if (o === this.current.answer) {
        this.score++;
        this.streak++;
        this.feedback = 'Correct!';
      } else {
        this.streak = 0;
        this.feedback = 'It means “' + this.current.answer + '”.';
      }
    },
    optClass(o) {
      if (this.picked === null) return '';
      if (o === this.current.answer) return 'right';
      return o === this.picked ? 'wrong' : '';
    },
    next() {
      if (this.round >= this.deck.length) {
        this.finished = true;
        return;
      }
      this.round++;
      this.picked = null;
      this.showHint = false;
      this.feedback = 'Pick the meaning.';
    },
    restart() {
      Object.assign(this, { deck: buildDeck(), round: 1, score: 0, streak: 0, picked: null, showHint: false, finished: false, feedback: 'Pick the meaning.' });
    },
    newPairGame,
    pairQ(g) {
      return g.state.deck[g.state.round - 1];
    },
    pickPair(g, item) {
      const q = this.pairQ(g);
      const st = g.state;
      st.picked = item;
      if (item === q.better) {
        st.score++;
        st.streak++;
        st.feedback = 'Correct! ';
      } else {
        st.streak = 0;
        st.feedback = 'Not quite. ';
      }
      st.feedback += q.better.name + ' ' + g.modes[q.mode].result + ' ' + q.worse.name.toLowerCase() + '.';
    },
    pairOptClass(g, item) {
      if (g.state.picked === null) return '';
      if (item === this.pairQ(g).better) return 'right';
      return item === g.state.picked ? 'wrong' : '';
    },
    nextPair(g) {
      const st = g.state;
      if (st.round >= st.deck.length) {
        st.finished = true;
        return;
      }
      Object.assign(st, { round: st.round + 1, picked: null, showHint: false, feedback: 'Pick the better ' + g.noun + '.' });
    },
    // Types each role, pauses, deletes it, then moves to the next one.
    startTyping() {
      if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
        this.typed = this.roles[0];
        return;
      }
      let roleIndex = 0;
      let deleting = false;
      const tick = () => {
        const word = this.roles[roleIndex];
        this.typed = deleting ? word.slice(0, this.typed.length - 1) : word.slice(0, this.typed.length + 1);
        let delay = deleting ? 60 : 110;
        if (!deleting && this.typed === word) {
          deleting = true;
          delay = 1600;
        } else if (deleting && this.typed === '') {
          deleting = false;
          roleIndex = (roleIndex + 1) % this.roles.length;
          delay = 300;
        }
        this.typeTimer = setTimeout(tick, delay);
      };
      tick();
    },
    // Highlights the nav link for the section currently on screen.
    watchSections() {
      this.observer = new IntersectionObserver(
        (entries) => {
          entries.forEach((e) => {
            if (e.isIntersecting) this.activeId = e.target.id;
          });
        },
        { rootMargin: '-45% 0px -50% 0px' }
      );
      this.links.forEach((l) => {
        const el = document.getElementById(l.id);
        if (el) this.observer.observe(el);
      });
    },
  },
};
</script>

<style>
@import url("https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,700;12..96,800&family=Figtree:wght@400;500;600;700&family=Dancing+Script:wght@700&display=swap");

/* Same layout as AY-Tech, recoloured for Linus Liew: deep green-charcoal page, emerald accent, warm cream text. */
:root {
  color-scheme: dark;
  --bg: #1b1f1d;
  --bg-deep: #141716;
  --surface: #242a27;
  --line: #36403b;
  --fg: #faf2df;
  --muted: #b9bdb0;
  --accent: #50c878;
  --accent-deep: #2f9e5a;
  --accent-soft: #a6e8bd;
  --gold: #ece090;
  --font-display: "Bricolage Grotesque", "Segoe UI", system-ui, sans-serif;
  --font-body: "Figtree", "Segoe UI", system-ui, sans-serif;
  --wrap: 1120px;
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; scroll-padding-top: 72px; }
body {
  margin: 0; background: var(--bg); color: var(--fg);
  font-family: var(--font-body); font-size: 17px; line-height: 1.6;
}
a { color: inherit; }
:focus-visible { outline: 2px solid var(--accent-soft); outline-offset: 3px; border-radius: 6px; }
.wrap { max-width: var(--wrap); margin-inline: auto; padding-inline: 20px; }
h1, h2, h3 { font-family: var(--font-display); line-height: 1.05; text-wrap: balance; margin: 0; }
.eyebrow {
  font-size: 13px; font-weight: 600; letter-spacing: .14em; text-transform: uppercase; color: var(--accent-soft);
}

/* Nav */
.nav {
  position: sticky; top: 0; z-index: 10;
  background: color-mix(in srgb, var(--bg) 88%, transparent); backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--line);
}
.nav .wrap { display: flex; align-items: center; justify-content: space-between; gap: 16px; padding-block: 10px; position: relative; }
.brand { display: flex; align-items: center; gap: 10px; text-decoration: none; font-family: var(--font-display); font-weight: 700; font-size: 20px; letter-spacing: .02em; }
.brand img { width: 44px; height: 44px; border-radius: 10px; object-fit: contain; }
.nav ul { list-style: none; display: flex; gap: 22px; margin: 0; padding: 0; font-weight: 700; }
.nav ul a { text-decoration: none; color: var(--muted); }
/* Text fills with the accent colour from left to right on hover / active */
.nav ul a span {
  background: linear-gradient(to right, var(--accent) 50%, var(--muted) 50%);
  background-size: 200% 100%; background-position: 100% 0;
  -webkit-background-clip: text; background-clip: text;
  -webkit-text-fill-color: transparent; color: transparent;
  transition: background-position 500ms ease;
}
.nav ul a:hover span, .nav ul a:focus-visible span, .nav ul a.active span { background-position: 0 0; }
.menu-btn { display: none; background: none; border: 1px solid var(--line); color: var(--fg); border-radius: 8px; padding: 6px 12px; font: inherit; cursor: pointer; }

/* Hero */
.hero { padding-block: 64px 72px; position: relative; overflow: hidden; }
.hero .wrap { display: grid; grid-template-columns: 1.1fr .9fr; gap: 40px; align-items: center; }
.hero h1 { font-size: clamp(44px, 7vw, 84px); font-weight: 800; letter-spacing: -.02em; margin-block: 14px 20px; }
.hero h1 em { font-style: normal; color: var(--accent); white-space: nowrap; }
.caret {
  display: inline-block; width: .08em; height: .85em; margin-left: .06em; vertical-align: -.05em;
  background: var(--gold); animation: blink .8s step-end infinite;
}
@keyframes blink { 50% { opacity: 0; } }
.hero p.lead { font-size: 19px; color: var(--muted); max-width: 38ch; margin: 0 0 30px; }
.actions { display: flex; flex-wrap: wrap; gap: 12px; }
.btn {
  display: inline-flex; align-items: center; gap: 8px; text-decoration: none; cursor: pointer;
  font: 600 16px var(--font-body); padding: 13px 22px; border-radius: 999px; border: 1.5px solid transparent;
  transition: transform .15s ease, background .15s ease, border-color .15s ease;
}
.btn:hover { transform: translateY(-2px); }
.btn-primary { background: var(--accent); color: #0f2a1a; }
.btn-primary:hover { background: var(--accent-soft); }
.btn-ghost { border-color: var(--line); color: var(--fg); background: transparent; }
.btn-ghost:hover { border-color: var(--accent); }

.portrait-stage { position: relative; aspect-ratio: 1; max-width: 100%; display: grid; place-items: center; }
.portrait-stage::before {
  content: ""; position: absolute; inset: 2%; border-radius: 50%;
  background: radial-gradient(circle, color-mix(in srgb, var(--accent) 26%, transparent), transparent 68%);
}
.portrait {
  position: relative; width: 72%; aspect-ratio: 1; object-fit: cover; border-radius: 50%;
  border: 6px solid var(--surface); box-shadow: 0 0 0 2px var(--accent);
  animation: float 6s ease-in-out infinite;
}
@keyframes float { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-12px); } }
.portrait-tag {
  position: absolute; right: 2%; bottom: 6%; background: var(--bg-deep); border: 1px solid var(--line);
  border-radius: 12px; padding: 10px 14px; font-size: 14px; color: var(--muted); max-width: 220px;
}
.portrait-tag strong { display: flex; align-items: center; gap: 8px; color: var(--fg); font-family: var(--font-display); font-size: 16px; }
.portrait-tag strong::before { content: ""; width: 8px; height: 8px; border-radius: 50%; background: var(--accent); }

/* Stats strip */
.strip { border-block: 1px solid var(--line); background: var(--bg-deep); }
.strip .wrap { display: grid; grid-template-columns: repeat(4, 1fr); gap: 20px; padding-block: 26px; }
.strip div b { display: block; font-family: var(--font-display); font-size: 30px; color: var(--accent-soft); font-variant-numeric: tabular-nums; }
.strip div span { color: var(--muted); font-size: 15px; }

/* Sections */
section.block { padding-block: 88px; }
.head { max-width: 620px; margin-bottom: 44px; }
.head h2 { font-size: clamp(34px, 5vw, 54px); font-weight: 700; margin-top: 10px; }
.head p { color: var(--muted); margin: 16px 0 0; }

/* Services */
.services { display: grid; grid-template-columns: repeat(2, 1fr); gap: 1px; background: var(--line); border: 1px solid var(--line); border-radius: 20px; overflow: hidden; }
.service { background: var(--bg); padding: 30px 28px; display: flex; flex-direction: column; gap: 10px; }
.service svg { width: 40px; height: 40px; }
.service h3 { font-size: 22px; font-weight: 700; }
.service p { margin: 0; color: var(--muted); }

/* Project showcase: Guess Translate Word keeps its own purple brand colours */
.product {
  --purple: #a63fdc; --purple-deep: #7d22b0; --lilac: #f6ecfd; --ok: #7be0a8; --bad: #ff9a8a;
  --font-script: "Dancing Script", "Brush Script MT", cursive;
  background: var(--purple); color: var(--lilac); border-radius: 28px; overflow: hidden;
  display: grid; grid-template-columns: .85fr 1.15fr;
}
.product-intro { padding: 44px 40px; display: flex; flex-direction: column; gap: 18px; background: var(--purple-deep); }
.product-intro img { width: 112px; height: 112px; border-radius: 26px; box-shadow: 0 10px 30px rgba(0,0,0,.25); }
.product-intro h3 { font-family: var(--font-script); font-size: 46px; font-weight: 700; line-height: 1; }
.product-intro p { margin: 0; color: color-mix(in srgb, var(--lilac) 82%, transparent); }
.product-intro .built-with { font-size: 14px; letter-spacing: .08em; text-transform: uppercase; font-weight: 600; }
.play-badge {
  align-self: flex-start; display: inline-flex; align-items: center; gap: 12px; padding: 9px 20px 9px 14px;
  background: #000; color: #fff; border: 1px solid #a6a6a6; border-radius: 10px; text-decoration: none;
  transition: transform .15s, box-shadow .15s;
}
.play-badge:hover { transform: translateY(-1px); box-shadow: 0 8px 20px rgba(0,0,0,.3); }
.play-badge:focus-visible { outline: 2px solid var(--lilac); outline-offset: 3px; }
.play-badge svg { width: 26px; height: 28px; flex: none; }
.play-badge span { display: flex; flex-direction: column; line-height: 1.1; }
.play-badge small { font-size: 11px; letter-spacing: .06em; text-transform: uppercase; }
.play-badge b { font-family: var(--font-body); font-size: 21px; font-weight: 500; letter-spacing: -.01em; }
.chips { display: flex; flex-wrap: wrap; gap: 8px; }
.chip { font-size: 14px; padding: 5px 12px; border-radius: 999px; background: rgba(255,255,255,.14); }
.feature-list { list-style: none; padding: 0; margin: 4px 0 0; display: grid; gap: 10px; }
.feature-list li { display: flex; gap: 10px; }
.feature-list li::before { content: "✓"; font-weight: 700; color: var(--lilac); }
.game { padding: 40px; display: flex; flex-direction: column; gap: 20px; }
.game-top { display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; font-size: 14px; }
.game-top .label { letter-spacing: .12em; text-transform: uppercase; font-weight: 600; }
.score { font-variant-numeric: tabular-nums; background: rgba(0,0,0,.18); padding: 5px 12px; border-radius: 999px; }
.card-word { background: var(--lilac); color: #3a1452; border-radius: 20px; padding: 30px 24px; text-align: center; }
.card-word small { display: block; font-size: 13px; letter-spacing: .12em; text-transform: uppercase; color: #8a5aa8; font-weight: 600; }
.card-word .word { font-family: var(--font-script); font-size: clamp(40px, 6vw, 58px); line-height: 1.15; margin-top: 6px; overflow-wrap: anywhere; }
.card-word .hint { font-size: 14px; color: #8a5aa8; margin-top: 4px; min-height: 1.4em; }
.options { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
.opt {
  font: 600 17px var(--font-body); padding: 15px 14px; border-radius: 14px; cursor: pointer;
  border: 2px solid rgba(255,255,255,.35); background: rgba(255,255,255,.08); color: var(--lilac);
  transition: background .15s, border-color .15s, transform .15s;
}
.opt:hover:not(:disabled) { background: rgba(255,255,255,.18); transform: translateY(-1px); }
.opt:disabled { cursor: default; }
.opt.right { background: var(--ok); border-color: var(--ok); color: #0e3a24; }
.opt.wrong { background: var(--bad); border-color: var(--bad); color: #4a120a; }
.game-foot { display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; min-height: 48px; }
.feedback { font-weight: 600; }
.btn-light { background: var(--lilac); color: var(--purple-deep); }
.btn-outline-light { background: transparent; color: var(--lilac); border-color: rgba(255,255,255,.4); }
.btn-outline-light:hover { border-color: var(--lilac); }

/* Guess Better Food / Animal reuse the product layout with their own brand colours */
.product-food { --purple: #b35200; --purple-deep: #8a3c00; --lilac: #fff1e3; --card: #ffdbbb; --card-ink: #4a2200; --card-soft: #9a4a10; }
.product-animal { --purple: #1f639e; --purple-deep: #154a7a; --lilac: #eaf5fe; --card: #cdeafd; --card-ink: #0d2f4d; --card-soft: #2d6a9c; }
:is(.product-food, .product-animal) .card-word { background: var(--card); color: var(--card-ink); }
:is(.product-food, .product-animal) .card-word small, :is(.product-food, .product-animal) .card-word .hint { color: var(--card-soft); }
:is(.product-food, .product-animal) .card-word .word { font-size: clamp(32px, 4.6vw, 44px); }
.pair-opt { display: flex; flex-direction: column; align-items: center; gap: 10px; padding: 14px; }
.pair-opt img { width: 100%; max-width: 132px; aspect-ratio: 1; border-radius: 12px; display: block; }
@media (max-width: 420px) { .options.pair-options { grid-template-columns: 1fr 1fr; } }

/* Experience */
.timeline { list-style: none; margin: 0; padding: 0; display: grid; gap: 14px; }
.job {
  display: grid; grid-template-columns: 180px 1fr; gap: 24px; padding: 24px 26px;
  background: var(--surface); border-radius: 16px; border-left: 4px solid var(--accent);
}
.job-period { font-size: 14px; font-weight: 600; letter-spacing: .06em; color: var(--gold); padding-top: 4px; font-variant-numeric: tabular-nums; }
.job h3 { font-size: 22px; }
.job-company { margin: 4px 0 10px; color: var(--accent-soft); font-weight: 500; }
.job ul { margin: 0; padding-left: 20px; color: var(--muted); }

/* About */
.about { display: grid; grid-template-columns: 1fr 1fr; gap: 48px; align-items: start; }
.about p { color: var(--muted); margin: 0 0 16px; max-width: 60ch; }
.values { display: grid; gap: 14px; }
.value { display: grid; grid-template-columns: 52px 1fr; gap: 16px; padding: 18px 20px; background: var(--surface); border-radius: 16px; }
.value .mark { font-family: var(--font-display); font-weight: 800; font-size: 28px; color: var(--accent); line-height: 1.1; font-variant-numeric: tabular-nums; }
.value h3 { font-size: 19px; margin-bottom: 4px; }
.value p { margin: 0; font-size: 15px; }

/* Contact */
.contact { background: var(--bg-deep); border-top: 1px solid var(--line); }
.contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 48px; }
.contact-list { display: grid; gap: 12px; align-content: start; }
.contact-item {
  display: flex; justify-content: space-between; align-items: center; gap: 16px; text-decoration: none;
  padding: 16px 20px; background: var(--surface); border: 1px solid var(--line); border-radius: 14px;
  overflow-wrap: anywhere; transition: border-color .15s ease, transform .15s ease;
}
.contact-item small { display: block; font-size: 13px; font-weight: 600; letter-spacing: .1em; text-transform: uppercase; color: var(--muted); }
.contact-item .arrow { color: var(--accent); font-size: 20px; transition: transform .15s ease; }
.contact-item:hover { border-color: var(--accent); }
.contact-item:hover .arrow { transform: translateX(4px); }
footer { padding-block: 28px; border-top: 1px solid var(--line); color: var(--muted); font-size: 14px; background: var(--bg-deep); }
footer .wrap { display: flex; justify-content: space-between; gap: 12px; flex-wrap: wrap; }

@media (max-width: 880px) {
  .hero .wrap, .about, .contact-grid, .product { grid-template-columns: 1fr; }
  .game, .product-intro { padding: 28px 22px; }
  .portrait-stage { max-width: 420px; margin-inline: auto; width: 100%; }
  .services { grid-template-columns: 1fr; }
  .strip .wrap { grid-template-columns: repeat(2, 1fr); }
  .job { grid-template-columns: 1fr; gap: 6px; }
  .menu-btn { display: inline-block; }
  .nav ul { display: none; position: absolute; left: 0; right: 0; top: 100%; flex-direction: column; gap: 0; background: var(--bg-deep); border-bottom: 1px solid var(--line); }
  .nav ul.open { display: flex; }
  .nav ul a { display: block; padding: 14px 20px; }
  section.block { padding-block: 64px; }
}
@media (max-width: 420px) { .options { grid-template-columns: 1fr; } }
/* Custom cursor: mint circle that blurs everything underneath it */
.has-cursor, .has-cursor * { cursor: none !important; }
.cursor {
  position: fixed; top: 0; left: 0; z-index: 9999; pointer-events: none;
  width: 0; height: 0; opacity: 0; transition: opacity .2s ease;
}
.cursor.visible { opacity: 1; }
.cursor::before {
  content: ""; position: absolute; left: -15px; top: -15px; width: 30px; height: 30px; border-radius: 50%;
  background: rgba(166, 232, 189, .3);
  -webkit-backdrop-filter: blur(6px); backdrop-filter: blur(6px);
  transition: transform .2s ease, background-color .2s ease;
}
.cursor.pressed::before { transform: scale(.9); }

/* Torchlight: a 200px dark green glow on the card under the cursor (position set from JS) */
.has-cursor :where(.service, .value, .job, .contact-item, .product, .opt, .strip .wrap > div) { position: relative; }
.has-cursor :where(.service, .value, .job, .contact-item, .product, .opt, .strip .wrap > div)::after {
  content: ""; position: absolute; inset: 0; border-radius: inherit; pointer-events: none;
  background: radial-gradient(200px circle at var(--tx, 50%) var(--ty, 50%), rgba(47, 158, 90, .3), transparent 100%);
  opacity: 0; transition: opacity .3s ease;
}
.has-cursor .torch-on::after { opacity: 1; }

/* Torchlight on text: letters within 200px of the cursor light up dark green (Home hero + section headings) */
@property --tg { syntax: "<color>"; inherits: false; initial-value: transparent; }
.has-cursor :where(.hero h1, .hero .typed, .hero .lead, .eyebrow, .head h2, .head p) {
  background-image: radial-gradient(200px circle at var(--tx, 50%) var(--ty, 50%), var(--tg), transparent), linear-gradient(currentColor, currentColor);
  -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent;
  transition: --tg .3s ease;
}
.has-cursor .torch-on:where(.hero h1, .hero .typed, .hero .lead, .eyebrow, .head h2, .head p) { --tg: #2f9e5a; }

@media (prefers-reduced-motion: reduce) {
  .opt:hover:not(:disabled) { transform: none; }
  .portrait, .caret { animation: none; }
  html { scroll-behavior: auto; }
  .btn:hover { transform: none; }
  .nav ul a span { transition: none; }
}
</style>
