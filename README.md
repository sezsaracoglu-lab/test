<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Philosophy of Science — Practice Quiz</title>
<style>
  :root{
    --ink:#1b2230;
    --ink-soft:#3a4456;
    --paper:#f4f5f7;
    --card:#ffffff;
    --line:#dde1e8;
    --teal:#2f7e7a;
    --teal-deep:#235e5b;
    --amber:#b9802a;
    --correct:#2f8f5b;
    --correct-bg:#e9f4ed;
    --wrong:#c0492f;
    --wrong-bg:#fbecea;
    --serif:"Iowan Old Style","Palatino Linotype",Palatino,Georgia,serif;
    --sans:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;
  }
  *{box-sizing:border-box}
  body{
    margin:0;background:var(--paper);color:var(--ink);
    font-family:var(--sans);line-height:1.5;
    -webkit-font-smoothing:antialiased;
  }
  .wrap{max-width:760px;margin:0 auto;padding:0 20px 64px}

  /* Header band */
  header{
    background:var(--ink);color:#eef0f4;margin-bottom:28px;
    border-bottom:3px solid var(--teal);
  }
  .head-inner{max-width:760px;margin:0 auto;padding:22px 20px 20px}
  .eyebrow{
    font-size:11px;letter-spacing:.18em;text-transform:uppercase;
    color:#9fb6b4;font-weight:600;margin:0 0 6px
  }
  header h1{
    font-family:var(--serif);font-weight:600;font-size:25px;
    margin:0;line-height:1.2;letter-spacing:.2px
  }
  header .sub{color:#aab3c2;font-size:13.5px;margin:7px 0 0}

  /* Progress rail */
  .progress{display:none;align-items:center;gap:14px;margin:0 0 22px}
  .bar{flex:1;height:6px;background:var(--line);border-radius:6px;overflow:hidden}
  .bar > span{display:block;height:100%;width:0;background:var(--teal);
    transition:width .35s ease}
  .meta{font-size:12.5px;color:var(--ink-soft);white-space:nowrap;font-variant-numeric:tabular-nums}
  .meta b{color:var(--ink)}

  /* Cards */
  .card{
    background:var(--card);border:1px solid var(--line);border-radius:10px;
    padding:26px 26px 22px;box-shadow:0 1px 2px rgba(27,34,48,.04)
  }
  .qno{font-size:11px;letter-spacing:.16em;text-transform:uppercase;
    color:var(--teal-deep);font-weight:700;margin:0 0 10px}
  .qtext{font-family:var(--serif);font-size:20px;line-height:1.34;margin:0 0 20px;color:var(--ink)}

  .opts{display:flex;flex-direction:column;gap:10px}
  .opt{
    display:flex;gap:13px;align-items:flex-start;width:100%;text-align:left;
    background:#fbfcfd;border:1.5px solid var(--line);border-radius:8px;
    padding:13px 15px;cursor:pointer;font:inherit;font-size:15.5px;color:var(--ink);
    transition:border-color .15s,background .15s;
  }
  .opt:hover:not(:disabled){border-color:var(--teal);background:#f3f9f8}
  .opt:disabled{cursor:default}
  .opt:focus-visible{outline:2.5px solid var(--teal);outline-offset:2px}
  .key{
    flex:none;width:24px;height:24px;border-radius:6px;background:#eceef2;
    color:var(--ink-soft);font-size:12.5px;font-weight:700;
    display:flex;align-items:center;justify-content:center;margin-top:1px
  }
  .opt.correct{border-color:var(--correct);background:var(--correct-bg)}
  .opt.correct .key{background:var(--correct);color:#fff}
  .opt.wrong{border-color:var(--wrong);background:var(--wrong-bg)}
  .opt.wrong .key{background:var(--wrong);color:#fff}
  .opt.muted{opacity:.6}

  .explain{
    margin-top:18px;border-left:3px solid var(--teal);background:#f4f8f8;
    padding:13px 16px;border-radius:0 7px 7px 0;font-size:14.5px;color:var(--ink-soft);
    display:none
  }
  .explain.show{display:block}
  .explain .verdict{font-weight:700;margin-right:6px}
  .explain .verdict.ok{color:var(--correct)}
  .explain .verdict.no{color:var(--wrong)}

  .row{display:flex;justify-content:space-between;align-items:center;margin-top:20px;gap:12px}
  .hint{font-size:12.5px;color:#8a93a3}
  .btn{
    font:inherit;font-size:15px;font-weight:600;border:none;border-radius:8px;
    padding:11px 22px;cursor:pointer;background:var(--teal);color:#fff;
    transition:background .15s,transform .05s
  }
  .btn:hover{background:var(--teal-deep)}
  .btn:active{transform:translateY(1px)}
  .btn:focus-visible{outline:2.5px solid var(--ink);outline-offset:2px}
  .btn.ghost{background:transparent;color:var(--teal-deep);border:1.5px solid var(--line)}
  .btn.ghost:hover{background:#f1f4f4;border-color:var(--teal)}
  .btn[disabled]{opacity:.4;cursor:default}
  .btn[disabled]:hover{background:var(--teal)}

  /* Start + end */
  .lead{font-size:15.5px;color:var(--ink-soft);margin:0 0 18px}
  .facts{display:flex;gap:10px;flex-wrap:wrap;margin:0 0 22px}
  .chip{font-size:12.5px;background:#eef1f4;border:1px solid var(--line);
    border-radius:20px;padding:5px 13px;color:var(--ink-soft)}
  .chip b{color:var(--ink)}

  .score-num{font-family:var(--serif);font-size:54px;font-weight:600;line-height:1;color:var(--ink)}
  .score-num span{font-size:24px;color:var(--ink-soft)}
  .score-pct{font-size:15px;color:var(--ink-soft);margin:8px 0 0}
  .band{margin:16px 0 6px;font-size:15px;color:var(--ink-soft)}

  /* Review */
  .review{margin-top:26px;display:none}
  .review.show{display:block}
  .review h2{font-family:var(--serif);font-size:18px;margin:0 0 14px;color:var(--ink)}
  .rev-item{border-top:1px solid var(--line);padding:16px 0}
  .rev-q{font-family:var(--serif);font-size:15.5px;margin:0 0 8px}
  .rev-q .rno{color:var(--teal-deep);font-weight:700}
  .rev-line{font-size:14px;margin:3px 0;color:var(--ink-soft)}
  .rev-line .tag{font-weight:700;font-size:11px;letter-spacing:.08em;text-transform:uppercase;margin-right:7px}
  .tag.ok{color:var(--correct)} .tag.no{color:var(--wrong)} .tag.ans{color:var(--teal-deep)}
  .rev-why{font-size:13.5px;color:#737d8c;margin:6px 0 0;font-style:italic}

  @media (max-width:520px){
    .qtext{font-size:18px}.opt{font-size:14.5px}
    .head-inner{padding:18px 16px}.card{padding:20px 18px}
  }
  @media (prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<header>
  <div class="head-inner">
    <p class="eyebrow">History &amp; Methods of Psychology · Block 1.4</p>
    <h1>Philosophy of Science — Practice Exam</h1>
    <p class="sub">30 multiple-choice questions · Lecture (Lindemann) + synthesized reading notes</p>
  </div>
</header>

<div class="wrap">
  <div class="progress" id="progress">
    <div class="bar"><span id="barfill"></span></div>
    <div class="meta">Q <b id="cur">1</b> / 30 · Score <b id="scoreLive">0</b></div>
  </div>

  <main id="screen"></main>
</div>

<script>
/* ---------- Question bank ---------- */
const QUESTIONS = [
 {q:"A deductive-nomological explanation accounts for a phenomenon by…",
  o:[["showing how it can be deduced from general laws/principles together with initial conditions",1],
     ["inferring the most plausible cause from an observed effect",0],
     ["generalising from a series of repeated observations",0],
     ["demonstrating that no observation could ever refute it",0]],
  e:"D-N = nomological (general laws) plus a deductive structure: you subsume the event under a law and conditions. The distractors are abduction, induction, and (the opposite of) falsifiability."},

 {q:"On the pragmatist account of knowledge in the lecture, truth is best understood as…",
  o:[["correspondence between a theory and mind-independent nature",0],
     ["success — knowledge that works in coping with the world",1],
     ["coherence with the rest of one's existing knowledge",0],
     ["whatever a scientific community happens to agree on",0]],
  e:"Pragmatism: meaning comes from practical use and truth is success. Correspondence is the realist criterion; coherence is the idealist one."},

 {q:"Which feature distinguishes induction from deduction?",
  o:[["It moves from general statements to particular observations",0],
     ["Its conclusion is guaranteed by the logical form of the argument",0],
     ["Its conclusion can be false even when all the premises are true",1],
     ["It merely restates information already contained in the premises",0]],
  e:"Induction generalises beyond the observed cases, so it is not necessarily truth-preserving. The other three options all describe deduction."},

 {q:"Seeing that the street is wet and concluding 'it must have been raining' is an example of…",
  o:[["deduction from a general law",0],
     ["abduction — inference to the best explanation",1],
     ["inductive generalisation",0],
     ["verification of a hypothesis",0]],
  e:"Abduction reasons from an outcome back to a likely precondition. It generates hypotheses but carries no logical certainty."},

 {q:"In Merton's CUDOS norms, 'organized skepticism' is the norm that…",
  o:[["the products of science belong to the community, not the individual",0],
     ["claims are judged regardless of the claimant's personal or social attributes",0],
     ["scientists should be motivated by truth rather than other interests",0],
     ["science must remain open to falsifying its currently accepted theories",1]],
  e:"Organized skepticism is the readiness to subject even accepted theory to critical scrutiny — Merton's central marker separating science from pseudo-science. The other options are communism, universalism and disinterestedness."},

 {q:"A reviewer rejects the idea that a finding should be trusted more because its author is a famous professor. Which CUDOS norm does this protect?",
  o:[["Communism",0],["Universalism",1],["Disinterestedness",0],["Organized skepticism",0]],
  e:"Universalism: the acceptance of a claim must not depend on the personal or social attributes of whoever makes it."},

 {q:"How did Sellars (1963) characterise the relationship between common-sense and scientific knowledge?",
  o:[["As two incommensurable paradigms with no shared standards",0],
     ["As a strict conflict in which science replaces common sense",0],
     ["As a continuum, with science as an extension of ordinary human practice",1],
     ["As identical, since both rest on theory-neutral observation",0]],
  e:"Sellars saw continuity rather than conflict: science extends everyday reasoning. (Don't confuse this with Sellars's separate attack on the 'myth of the given'.)"},

 {q:"In the empirical research cycle, deriving a specific testable hypothesis from a theory is an instance of ___ ; arriving at an empirical law from many observations is an instance of ___ .",
  o:[["induction; deduction",0],
     ["deduction; induction",1],
     ["abduction; deduction",0],
     ["verification; falsification",0]],
  e:"Theory → hypothesis is deductive (the conclusion is contained in the theory); observations → empirical generalisation is inductive."},

 {q:"Locke's doctrine of the tabula rasa is the claim that…",
  o:[["the mind is innately furnished with ideas such as God and mathematics",0],
     ["to exist is to be perceived",0],
     ["we perceive only inferences about reality, never reality directly",0],
     ["at birth the mind is a blank slate, with nothing in it that was not first in experience",1]],
  e:"Tabula rasa denies innate ideas — Locke's direct rejection of Descartes' nativism. The distractors belong to Descartes, Berkeley and Helmholtz."},

 {q:"For Locke, 'secondary qualities' are those that…",
  o:[["produce ideas that do not resemble their cause, such as colour",1],
     ["produce ideas that resemble the object, such as size and shape",0],
     ["exist only in the perceiving mind of God",0],
     ["are the innate categories the mind imposes on experience",0]],
  e:"Primary qualities (shape, motion) produce resembling ideas; secondary qualities (colour, sound) do not. The basin paradox — the same water felt as hot and cold — motivates the split."},

 {q:"Berkeley escapes the threat of solipsism that his idealism seems to create by appealing to…",
  o:[["Kant's unknowable thing-in-itself",0],
     ["the primary qualities that resemble their objects",0],
     ["God, whose continuous perception sustains an objective, shared reality",1],
     ["Hume's three laws of association",0]],
  e:"'To be is to be perceived' risks leaving only my own ideas. Berkeley's escape is a universal mind — God — whose perception keeps reality objective (objective idealism)."},

 {q:"According to Hume, when we judge that one event causes another, all we actually observe is…",
  o:[["a necessary connection given directly in the impressions",0],
     ["constant conjunction and succession, but not any necessity",1],
     ["an innate category the mind brings to experience",0],
     ["a correspondence rule linking theory to observation",0]],
  e:"Necessity is never in the impressions; it is projected onto the world by a habit of mind. We only ever see events regularly co-occurring and one following the other."},

 {q:"In Hume's system, the faint copies that sensations leave behind — which can be recalled and combined — are called…",
  o:[["impressions",0],["ideas",1],["phenomena",0],["elements",0]],
  e:"Impressions are lively and come from sensation; ideas are their faint copies. 'Phenomena' is Kant's term; 'elements' is Mach's."},

 {q:"The 'problem of induction', illustrated by the swan example, is the point that…",
  o:[["a single counter-example can never refute a general law",0],
     ["observation statements have no meaning at all",0],
     ["all theories are equally well supported by the same evidence",0],
     ["no finite number of confirming observations can guarantee a universal law",1]],
  e:"'All swans are white' can be confirmed endlessly, yet the next swan may falsify it — universal laws cover an infinite domain and can never be conclusively verified."},

 {q:"Kant's response to Hume was to argue that the order we find in experience…",
  o:[["is given directly in theory-neutral sense data",0],
     ["is merely a habit projected onto events",0],
     ["is imposed by innate categories of the mind, not read off the senses",1],
     ["corresponds to the thing-in-itself as it really is",0]],
  e:"Kant grants Hume that order isn't in the senses, but locates it in the mind's categories. The thing-in-itself stays unknowable; we know only phenomena."},

 {q:"Helmholtz's claim that perception is an 'unconscious inference' commits him to…",
  o:[["direct realism — perception delivers objects as they are",0],
     ["indirect realism — we know inferences about reality, never reality itself",1],
     ["idealism — only minds and ideas exist",0],
     ["nativism — the categories of perception are innate",0]],
  e:"Impoverished input (a 2-D retina yielding 3-D depth, illusions) is matched against stored experience to build the percept, so we access representations, not reality directly."},

 {q:"In Comte's three-stage law, explanations appealing to abstract conceptual forces such as 'natural laws' or 'human nature' belong to the…",
  o:[["theological stage",0],
     ["metaphysical stage",1],
     ["positive stage",0],
     ["paradigmatic stage",0]],
  e:"Theological = supernatural agents; metaphysical = abstract forces; positive = observation alone. ('Paradigmatic' is Kuhn, not Comte.)"},

 {q:"Mach's 'economy principle' holds that the aim of science is…",
  o:[["the reduction of all sciences to physics through bridge laws",0],
     ["the discovery of the hidden causes underlying sensations",0],
     ["the most economical description of the greatest range of observations",1],
     ["the falsification of bold conjectures",0]],
  e:"For Mach, laws merely describe relations among sensations/elements and explanation invokes no hidden causes — science seeks the most economical description. Reduction-to-physics is the positivists' route to unity, not Mach's."},

 {q:"On the logical positivists' verifiability theory of meaning, a statement is meaningful only if…",
  o:[["it can be deduced from a higher-level theory",0],
     ["it has survived repeated attempts at refutation",0],
     ["there is a method by which it could be shown true or false",1],
     ["it fits within a currently accepted paradigm",0]],
  e:"Meaning is the method of verification; a statement with no possible verification ('God is love' — it can't even be wrong) is literally meaningless. Surviving refutation is Popper; paradigm-fit is Kuhn."},

 {q:"Within the logical positivist 'received view', correspondence rules serve to…",
  o:[["link unobservable theoretical terms to possible observations",1],
     ["reduce a higher-level theory to a lower one via bridge laws",0],
     ["separate the context of justification from the context of discovery",0],
     ["establish the incommensurability of competing paradigms",0]],
  e:"Correspondence rules tie theoretical terms (electron, intelligence) into the observational network through a deductive web, so that unobservables stay meaningful."},

 {q:"The synthesized notes present behaviourism as psychology's attempt to…",
  o:[["refute the thesis that the sciences can be unified",0],
     ["defend the explanatory role of unobservable mental states",0],
     ["apply Kuhn's paradigm model to psychology",0],
     ["comply with unified science by restricting itself to observable stimuli and responses",1]],
  e:"Unified science wanted psychology to reduce toward physics; behaviourism's self-limitation to observable S–R was that attempt — and its failure is taken to count against the unification ideal."},

 {q:"The positivist distinction between the context of justification and the context of discovery implies that…",
  o:[["the social and historical origin of an idea is central to its rationality",0],
     ["how an idea was first thought of is irrelevant to assessing whether it is true",1],
     ["theories can never be assessed rationally at all",0],
     ["discovery and justification are incommensurable paradigms",0]],
  e:"Only logic and evidence (justification) bear on a theory's standing; the psychology or biography of discovery (coffee, jogging, the scientist's politics) is left to psychologists. Kuhn later denies exactly this separation."},

 {q:"The later Wittgenstein's slogan that 'meaning is use' within a language game implies that…",
  o:[["every meaningful statement must be conclusively verifiable",0],
     ["theories can be conclusively refuted by single observations",0],
     ["an observation language cannot serve as a timeless, context-free demarcation criterion",1],
     ["all the sciences reduce to one physical language",0]],
  e:"If words get meaning from a rule-governed practice — a 'form of life' — there is no neutral observation language standing outside all practices to ground demarcation; some language games even create facts rather than report them."},

 {q:"Sellars's 'myth of the given' is the rejection of the idea that…",
  o:[["some mental states are directly, privately and infallibly known and can ground all other knowledge",1],
     ["many incompatible theories can fit the same data",0],
     ["observation is shaped by the observer's concepts",0],
     ["statements are confronted by experience only as a whole",0]],
  e:"There are no indubitable sense-data foundations; even introspective reports are a fallible, theory-laden theory about oneself, so knowledge becomes irreducibly linguistic. The distractors are underdetermination, Hanson and Quine."},

 {q:"Quine's epistemological holism (from 'Two Dogmas of Empiricism') is the thesis that…",
  o:[["there is a sharp, principled line between analytic and synthetic truths",0],
     ["each statement can be confirmed or refuted on its own",0],
     ["statements are not tested in isolation; the whole web of belief faces experience together",1],
     ["observation reports are entirely free of theory",0]],
  e:"Quine attacks both dogmas — the analytic/synthetic split and reductive testing-in-isolation. Theories meet evidence 'as a corporate body', so no single statement is immune and none is tested alone."},

 {q:"Hanson's example of Kepler and Tycho watching the sunrise is meant to establish that…",
  o:[["no universal law can be conclusively verified",0],
     ["observation is theory-laden — what one sees depends on the concepts one brings",1],
     ["scientific progress is cumulative across revolutions",0],
     ["falsification proceeds by modus tollens",0]],
  e:"A heliocentrist and a geocentrist do not 'see the same thing'. There are no uninterpreted data, so facts cannot be the neutral arbiter between theories."},

 {q:"Which statement best captures the Quine–Duhem (underdetermination) thesis as the notes present it?",
  o:[["A single failed prediction always conclusively refutes the theory it tested",0],
     ["Observation and theory are fully independent of one another",0],
     ["Every theory is exactly as well supported as every other, so theory choice is arbitrary",0],
     ["Many theories fit the same evidence, so evidence alone can't fix theory choice — but this does not mean 'anything goes'",1]],
  e:"Because the web of belief is holistic, a clash can be absorbed by adjusting elsewhere, and several theories survive the same data. The notes stress Quine himself rejected the relativist reading: there is still a continuum from near-pure theory to fairly theory-independent observation."},

 {q:"Popper held that falsification, unlike verification, is logically clean because it relies on…",
  o:[["inductive generalisation from confirming instances",0],
     ["modus tollens — if T then P; not-P; therefore not-T",1],
     ["the graded confirmation function Carnap proposed",0],
     ["correspondence rules between theory and observation",0]],
  e:"Universal laws can't be verified (the induction problem), but one falsifying instance refutes them deductively via modus tollens — which is why falsifiability replaces verifiability as Popper's demarcation criterion."},

 {q:"Kuhn's claim that competing paradigms are 'incommensurable' means that…",
  o:[["they can be ranked precisely by their degree of falsifiability",0],
     ["each can be reduced to the other through bridge laws",0],
     ["there are no neutral facts shared across them, so empirical adequacy cannot decide between them",1],
     ["they jointly accumulate into ever-truer science",0]],
  e:"Paradigm change is a Gestalt switch (the duck–rabbit), done partly on faith. With no cross-paradigm measure there is no cumulative progress across revolutions and no demarcation criterion between paradigms. Ranking by falsifiability is Popper's view."},

 {q:"On Lakatos's account, a research programme counts as 'progressive' rather than 'degenerating' when…",
  o:[["its hard core is abandoned at the first anomaly",0],
     ["its protective belt generates confirmed novel predictions, not just patches that absorb anomalies",1],
     ["it is immune to any possible falsification",0],
     ["social and historical factors alone settle which programme wins",0]],
  e:"The hard core (negative heuristic) is shielded by an adjustable protective belt. The programme is progressive if its empirical content grows — e.g. predicting and then discovering a new planet — and degenerating if it only makes ad hoc excuses. Rational choice is therefore a-posteriori. The last option is closer to Kuhn."}
];

/* ---------- State ---------- */
let order, idx, score, answered, picks;

function shuffle(a){for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]];}return a;}

function reset(){
  // keep question order (it follows the course arc) but shuffle the OPTIONS each run
  order = QUESTIONS.map(item=>{
    const opts = shuffle(item.o.map(([text,correct],i)=>({text,correct:!!correct})));
    return {q:item.q, e:item.e, opts};
  });
  idx=0; score=0; answered=false; picks=new Array(order.length).fill(null);
}

/* ---------- Screens ---------- */
const screen=document.getElementById('screen');
const progress=document.getElementById('progress');
const barfill=document.getElementById('barfill');
const curEl=document.getElementById('cur');
const scoreLiveEl=document.getElementById('scoreLive');

function showStart(){
  progress.style.display='none';
  screen.innerHTML=`
    <div class="card">
      <p class="qno">Self-test · Block 1.4</p>
      <h2 class="qtext" style="margin-bottom:14px">Thirty questions across the whole arc: epistemology and reasoning, the empiricist backstory, and the rise and fall of logical positivism.</h2>
      <p class="lead">One answer per question. You'll get the correct option and a short explanation immediately after each pick, then a full review at the end.</p>
      <div class="facts">
        <span class="chip"><b>30</b> questions</span>
        <span class="chip">Options <b>reshuffled</b> every attempt</span>
        <span class="chip">Keys <b>1–4</b> to answer, <b>Enter</b> to advance</span>
      </div>
      <div class="row" style="justify-content:flex-start">
        <button class="btn" id="startBtn">Start the quiz</button>
      </div>
    </div>`;
  document.getElementById('startBtn').onclick=()=>{reset();renderQ();};
}

function renderQ(){
  const item=order[idx];
  progress.style.display='flex';
  barfill.style.width=((idx)/order.length*100)+'%';
  curEl.textContent=idx+1;
  scoreLiveEl.textContent=score;
  answered = picks[idx]!==null;

  const letters=['A','B','C','D'];
  screen.innerHTML=`
    <div class="card">
      <p class="qno">Question ${idx+1} of ${order.length}</p>
      <h2 class="qtext">${item.q}</h2>
      <div class="opts" id="opts">
        ${item.opts.map((o,i)=>`
          <button class="opt" data-i="${i}">
            <span class="key">${letters[i]}</span><span>${o.text}</span>
          </button>`).join('')}
      </div>
      <div class="explain" id="explain"></div>
      <div class="row">
        <span class="hint" id="hint">Pick an answer — or press 1–4.</span>
        <button class="btn" id="next" disabled>${idx===order.length-1?'See results':'Next question'}</button>
      </div>
    </div>`;

  const optBtns=[...screen.querySelectorAll('.opt')];
  optBtns.forEach(b=>b.onclick=()=>choose(parseInt(b.dataset.i)));
  document.getElementById('next').onclick=advance;

  if(answered) lockIn(picks[idx], optBtns); // restore if revisiting (not used currently, but safe)
}

function choose(i){
  if(answered) return;
  answered=true; picks[idx]=i;
  const item=order[idx];
  const optBtns=[...screen.querySelectorAll('.opt')];
  lockIn(i, optBtns);
  const correct=item.opts[i].correct;
  if(correct) score++;
  scoreLiveEl.textContent=score;

  const ex=document.getElementById('explain');
  ex.innerHTML=`<span class="verdict ${correct?'ok':'no'}">${correct?'Correct.':'Not quite.'}</span>${item.e}`;
  ex.classList.add('show');
  document.getElementById('next').disabled=false;
  document.getElementById('hint').textContent='Press Enter for the next question.';
  document.getElementById('next').focus();
}

function lockIn(chosen, optBtns){
  const item=order[idx];
  optBtns.forEach((b,i)=>{
    b.disabled=true;
    if(item.opts[i].correct) b.classList.add('correct');
    if(i===chosen && !item.opts[i].correct) b.classList.add('wrong');
    if(i!==chosen && !item.opts[i].correct) b.classList.add('muted');
  });
}

function advance(){
  if(picks[idx]===null) return;
  if(idx===order.length-1){showEnd();return;}
  idx++; renderQ();
  window.scrollTo({top:0,behavior:'smooth'});
}

function showEnd(){
  barfill.style.width='100%';
  progress.style.display='none';
  const pct=Math.round(score/order.length*100);
  let band;
  if(pct>=85) band="Strong command of the material — you could field these on the exam.";
  else if(pct>=70) band="Solid. A focused pass over the misses below should close the gap.";
  else if(pct>=50) band="A working grasp with real gaps — the review section is where the value is.";
  else band="Worth a proper re-read before retaking; use the explanations below to rebuild the arc.";

  const letters=['A','B','C','D'];
  const reviewHTML=order.map((item,qi)=>{
    const pick=picks[qi];
    const correctIdx=item.opts.findIndex(o=>o.correct);
    const got = pick===correctIdx;
    return `
      <div class="rev-item">
        <p class="rev-q"><span class="rno">Q${qi+1}.</span> ${item.q}</p>
        <p class="rev-line"><span class="tag ${got?'ok':'no'}">${got?'You · correct':'You'}</span>${pick===null?'<em>skipped</em>':letters[pick]+'. '+item.opts[pick].text}</p>
        ${got?'':`<p class="rev-line"><span class="tag ans">Answer</span>${letters[correctIdx]}. ${item.opts[correctIdx].text}</p>`}
        <p class="rev-why">${item.e}</p>
      </div>`;
  }).join('');

  screen.innerHTML=`
    <div class="card" style="text-align:center">
      <p class="qno">Result</p>
      <div class="score-num">${score}<span> / ${order.length}</span></div>
      <p class="score-pct">${pct}%</p>
      <p class="band">${band}</p>
      <div class="row" style="justify-content:center;gap:10px;flex-wrap:wrap">
        <button class="btn" id="retake">Retake (reshuffled)</button>
        <button class="btn ghost" id="toggleRev">Review all answers</button>
      </div>
    </div>
    <section class="review" id="review">
      <h2>Full review</h2>
      ${reviewHTML}
    </section>`;
  document.getElementById('retake').onclick=()=>{reset();renderQ();window.scrollTo({top:0});};
  const rev=document.getElementById('review');
  document.getElementById('toggleRev').onclick=(e)=>{
    rev.classList.toggle('show');
    e.target.textContent=rev.classList.contains('show')?'Hide review':'Review all answers';
    if(rev.classList.contains('show')) rev.scrollIntoView({behavior:'smooth'});
  };
}

/* ---------- Keyboard ---------- */
document.addEventListener('keydown',e=>{
  if(['1','2','3','4'].includes(e.key)){
    const i=parseInt(e.key)-1;
    const btn=screen.querySelector(`.opt[data-i="${i}"]`);
    if(btn && !answered) choose(i);
  }else if(e.key==='Enter'||e.key==='ArrowRight'){
    const next=document.getElementById('next');
    if(next && !next.disabled){e.preventDefault();advance();}
  }
});

reset();
showStart();
</script>
</body>
</html>
