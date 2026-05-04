<script lang="ts">
  import { onMount } from 'svelte';
  import * as m from '$paraglide/messages.js';

  const quotes: { text: string; author: string }[] = [
    { text: "It's not who I am underneath, but what I do that defines me.", author: 'Batman' },
    { text: 'A hero can be anyone.', author: 'Batman' },
    {
      text: 'The night is darkest just before the dawn. And I promise you, the dawn is coming.',
      author: 'Batman',
    },
    { text: 'Why do we fall? So that we can learn to pick ourselves up.', author: 'Batman' },
    {
      text: "Sometimes the truth isn't good enough, sometimes people deserve more.",
      author: 'Batman',
    },
    { text: "I'm whatever Gotham needs me to be.", author: 'Batman' },
    { text: 'I have one power. I never give up.', author: 'Batman' },
    { text: 'It’s not who we are but what we do that defines us.', author: 'Batman' },
    {
      text: 'You focus on the trivial, and lose sight of what is most important, change is impossible in this fog of ignorance.',
      author: 'Itachi',
    },
    {
      text: "If you begin to regret, you'll dull your future decisions and let others make your choices for you",
      author: 'Erwin',
    },
    {
      text: 'Nobody can foretell the outcome. Each decision you make holds meaning only by affecting your next decision.',
      author: 'Erwin',
    },
    { text: 'It’s okay to be scared. It just gives us the chance to be brave.', author: 'Batman' },
    {
      text: 'They don’t define who you are- You Do. And not by your words, but by your actions. The Truth will come out but until then, I’m going to keep fighting. Just like you do.',
      author: 'Steve Rogers',
    },
    {
      text: 'Why do we fall, Bruce? So we can learn to pick ourselves up.',
      author: 'Thomas Wayne',
    },
    {
      text: 'It’s not about how much we lost. It’s about how much we have left.',
      author: 'Tony Stark',
    },
    { text: 'No amount of money ever bought a second of time.', author: 'Tony Stark' },
    { text: 'Part of the journey is the end.', author: 'Tony Stark' },
    { text: 'It’s an imperfect world, but it’s the only one we’ve got.', author: 'Tony Stark' },
    {
      text: "You've been called the DaVinci of your time, what do you have to say to that? Absolutely ridiculous, I don't paint.",
      author: 'Tony Stark',
    },
    { text: 'Genius, $, play.', author: '..' },
    {
      text: 'I’m the most intelligent, capable person on the planet. I’m not playing god. … I’ve been playing human.',
      author: 'Tony Stark',
    },
    {
      text: 'You can work hard, but if you don’t work smart you will work for the rest of your life.',
      author: 'Tony stark',
    },
    { text: "It's the friends you can call up at 3 a.m. that matter.", author: 'Tony Stark' },
    {
      text: "Religion. Ethics. Morality. These are just words. They're empty. It's just noise. At the end of the day, what matters is the truth.",
      author: 'Tony Stark',
    },
    {
      text: 'The lesson is that you can still make mistakes and be forgiven. Maybe rectify',
      author: 'Tony Stark',
    },
    {
      text: 'Experience teaches slowly, Robin.  And at a cost of many mistakes.',
      author: 'Batman',
    },
    {
      text: 'Astronomy is more than mere fun, Dick. It helps give us a sense of proportion. Reminds us how little we are, really.',
      author: 'Batman',
    },
    { text: "Don't let fear decide your future.", author: 'Unknown' },
    { text: 'The mind is everything. What you think, you become.', author: 'Buddha' },
    {
      text: 'Success is the sum of small efforts, repeated day in and day out.',
      author: 'Robert Collier',
    },
    {
      text: 'The future belongs to those who believe in the beauty of their dreams.',
      author: 'Eleanor Roosevelt',
    },
    { text: "Believe you can and you're halfway there.", author: 'Theodore Roosevelt' },
    {
      text: 'It does not matter how slowly you go as long as you do not stop.',
      author: 'Confucius',
    },
    {
      text: 'Success is not final, failure is not fatal: it is the courage to continue that counts.',
      author: 'Winston Churchill',
    },
    { text: 'The best way to predict the future is to create it.', author: 'Peter Drucker' },
    { text: 'You miss 100% of the shots you don’t take.', author: 'Wayne Gretzky' },
    { text: "Don't watch the clock; do what it does. Keep going.", author: 'Sam Levenson' },
    {
      text: 'The difference between ordinary and extraordinary is that little extra.',
      author: 'Jimmy Johnson',
    },
    { text: 'Act as if what you do makes a difference. It does.', author: 'William James' },
    {
      text: "That's life, Robin, full of ups and downs. It ill befits any of us to become too confident.",
      author: 'Batman',
    },
    {
      text: 'I never stop to think about my shortcomings. I just take action.',
      author: 'Superman',
    },
    {
      text: 'Human mechanisms are made by human hands, Robin. None of them is infallible. It is a lesson that must be faced.',
      author: 'Batman',
    },
    { text: 'You will be tempted to think the easy way is the right way.', author: 'Batman' },
    { text: 'A sound mind and a sound body. A worthy goal', author: 'Batman' },
    { text: 'Be prepared', author: 'Batman' },
    {
      text: 'You start pretending to have fun; you might even have a little by accident.',
      author: 'Alfred',
    },
    { text: 'It’s a beautiful night, Alfred. I think I’ll take a walk.', author: 'Batman' },
    {
      text: "You're supposed to be such a hotshot. Bane believes you are, anyway. I used to, too. Now I think you're all bluff, Masked Man",
      author: 'Bane',
    },
    {
      text: "Deep down, you may still be that same great kid you used to be. But it's not who you are underneath, it's what you do that defines you.",
      author: 'Batman',
    },
    {
      text: 'Everyone has a choice. The question is whether we’re brave enough to make the right one.',
      author: 'Batman',
    },
    {
      text: 'how Batman can possibly run a multibillion-dollar business empire during the day and fight crime at night, when… well, you can do the math.',
      author: 'Batman',
    },
    {
      text: "I need to crank up the Batcave's back-up generator. You're with me. You secure the Batcave entrance. It's in the study.",
      author: 'Batman',
    },
    {
      text: "I'm not sold on having tasks in a pomobat app. I suppose I am partial to the idea of separation of concerns. While I use a software-based timer for focus sessions, I track tasks with pen and paper, or sometimes markdown files. I like to find the most ergonomic and frictionless tool for a particular problem, and I can't see myself using this app to track my tasks.",
      author: 'Eklavya11',
    },
  ];

  let currentQuote = $state({ text: '', author: '' });

  function getNewQuote() {
    let newQuote;
    do {
      newQuote = quotes[Math.floor(Math.random() * quotes.length)];
    } while (newQuote === currentQuote && quotes.length > 1);
    currentQuote = newQuote;
  }

  onMount(() => {
    getNewQuote();
  });
</script>

<div class="section">
  <div class="header">
    <h2>Quotes</h2>
    <p>Motivation for you</p>
  </div>

  <div class="quote-card">
    <p class="quote-text">"{currentQuote.text}"</p>
    <p class="quote-author">— {currentQuote.author}</p>
  </div>

  <button class="new-quote-btn" onclick={getNewQuote}> Get Another Quote </button>
</div>

<style>
  .section {
    display: flex;
    flex-direction: column;
    padding: 32px 20px;
    gap: 24px;
  }

  .header h2 {
    font-size: 1.1rem;
    font-weight: 400;
    color: var(--color-short-round);
    letter-spacing: 0.04em;
    margin-bottom: 4px;
  }

  .header p {
    font-size: 0.8rem;
    color: var(--color-foreground-darker, var(--color-foreground));
    letter-spacing: 0.04em;
  }

  .quote-card {
    background: var(--color-background-light);
    border-radius: 8px;
    padding: 24px;
    border: 1px solid var(--color-separator);
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .quote-text {
    font-size: 1.2rem;
    font-style: italic;
    color: var(--color-foreground);
    line-height: 1.5;
  }

  .quote-author {
    font-size: 0.9rem;
    color: var(--color-foreground-darker);
    align-self: flex-end;
  }

  .new-quote-btn {
    padding: 10px 16px;
    background: var(--color-background-light);
    border: 1px solid var(--color-separator);
    border-radius: 6px;
    color: var(--color-foreground);
    cursor: pointer;
    transition: background 0.12s;
    align-self: flex-start;
  }

  .new-quote-btn:hover {
    background: var(--color-hover);
    color: var(--color-accent);
  }
</style>
