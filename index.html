import { useState } from "react";
import { AreaChart, Area, XAxis, YAxis, Tooltip, ResponsiveContainer } from "recharts";
import { Home, Compass, BookOpen, Users, User, Bell, Search, Plus, ChevronRight, Flame } from "lucide-react";

// ── Design tokens ───────────────────────────────────────────────
const C = {
  cream: "#F8F5F0", paper: "#FFFFFF", ink: "#1C1A17", inkSub: "#6B6560",
  inkMuted: "#ABA7A2", sage: "#527A57", sageBg: "#ECF2ED", sageDark: "#3D5E41",
  terra: "#C0694A", terraBg: "#FAF0EB", gold: "#C8943A", goldBg: "#FBF4E6",
  mauve: "#7868A8", mauveBg: "#F0EEF8", border: "rgba(28,26,23,0.08)",
  borderMed: "rgba(28,26,23,0.14)", shadow: "0 2px 12px rgba(28,26,23,0.06)",
};

// ── Data ─────────────────────────────────────────────────────────
const BOOKS = [
  { id:1, title:"The Midnight Library", author:"Matt Haig", progress:67, pagesRead:204, pages:304, shelf:"reading", rating:4, cover:{bg:"#1E2D4A",fg:"#E8D5B0",shape:"arc"} },
  { id:2, title:"Lessons in Chemistry", author:"Bonnie Garmus", progress:100, pagesRead:390, pages:390, shelf:"finished", rating:5, cover:{bg:"#4A5E3A",fg:"#F0E8D0",shape:"lines"} },
  { id:3, title:"Tomorrow, and Tomorrow", author:"Gabrielle Zevin", progress:45, pagesRead:216, pages:480, shelf:"reading", rating:null, cover:{bg:"#5C3D3D",fg:"#F5E8E0",shape:"grid"} },
  { id:4, title:"Piranesi", author:"Susanna Clarke", progress:100, pagesRead:272, pages:272, shelf:"finished", rating:5, cover:{bg:"#2A3847",fg:"#D0E8F5",shape:"arc"} },
  { id:5, title:"The Secret History", author:"Donna Tartt", progress:0, pagesRead:0, pages:559, shelf:"want", rating:null, cover:{bg:"#3A2D1E",fg:"#F0E8D8",shape:"diamond"} },
  { id:6, title:"Fourth Wing", author:"Rebecca Yarros", progress:0, pagesRead:0, pages:528, shelf:"want", rating:null, cover:{bg:"#4A1E2D",fg:"#F5D0E0",shape:"wave"} },
  { id:7, title:"Intermezzo", author:"Sally Rooney", progress:22, pagesRead:77, pages:352, shelf:"reading", rating:null, cover:{bg:"#2A4739",fg:"#D0F5E8",shape:"circle"} },
  { id:8, title:"James", author:"Percival Everett", progress:100, pagesRead:320, pages:320, shelf:"finished", rating:4, cover:{bg:"#47471E",fg:"#F5F5D0",shape:"lines"} },
];
const FEED = [
  { id:1, user:"Maya K.", initials:"MK", color:C.terra, action:"finished", book:"Lessons in Chemistry", time:"2h ago", cover:{bg:"#4A5E3A",fg:"#F0E8D0",shape:"lines"} },
  { id:2, user:"James R.", initials:"JR", color:C.mauve, action:"quote", quote:"The people we lose never really leave us. They become part of our thinking.", book:"Dune", time:"5h ago", cover:{bg:"#1E2D4A",fg:"#E8D5B0",shape:"arc"} },
  { id:3, user:"Priya S.", initials:"PS", color:C.sage, action:"progress", book:"Tomorrow, and Tomorrow", progress:45, time:"8h ago", cover:{bg:"#5C3D3D",fg:"#F5E8E0",shape:"grid"} },
  { id:4, user:"Leo T.", initials:"LT", color:C.gold, action:"review", book:"Piranesi", rating:5, review:"A perfect strange dream of a book. Read it slowly.", time:"1d ago", cover:{bg:"#2A3847",fg:"#D0E8F5",shape:"arc"} },
];
const MOODS = [
  { id:"cozy", label:"Cozy & Warm", icon:"🕯️", desc:"Cottagecore vibes", bg:C.goldBg, text:C.gold },
  { id:"sad", label:"Beautifully Sad", icon:"🌧️", desc:"Feelings, big ones", bg:C.mauveBg, text:C.mauve },
  { id:"epic", label:"Epic Adventure", icon:"🗺️", desc:"Worlds to explore", bg:C.sageBg, text:C.sageDark },
  { id:"thriller", label:"Fast & Gripping", icon:"⚡", desc:"Can't put it down", bg:C.terraBg, text:C.terra },
  { id:"mind", label:"Mind-Expanding", icon:"🔭", desc:"New worldviews", bg:"#F0EEF8", text:C.mauve },
  { id:"romance", label:"Tender Romance", icon:"🌸", desc:"Love in all forms", bg:"#FFF0F5", text:"#B05070" },
];
const CHART = [
  {m:"Jan",n:2},{m:"Feb",n:3},{m:"Mar",n:1},{m:"Apr",n:4},{m:"May",n:2},
  {m:"Jun",n:3},{m:"Jul",n:2},{m:"Aug",n:4},{m:"Sep",n:3},{m:"Oct",n:2},{m:"Nov",n:3},{m:"Dec",n:2},
];

// ── Sub-components ────────────────────────────────────────────────
const Ring = ({ pct, size=60, sw=4.5, color=C.sage }) => {
  const r = (size - sw) / 2, circ = 2 * Math.PI * r;
  return (
    <svg width={size} height={size} style={{ transform:"rotate(-90deg)", flexShrink:0 }}>
      <circle cx={size/2} cy={size/2} r={r} fill="none" stroke={C.border} strokeWidth={sw} />
      <circle cx={size/2} cy={size/2} r={r} fill="none" stroke={color} strokeWidth={sw}
        strokeDasharray={circ} strokeDashoffset={circ - (pct/100)*circ}
        strokeLinecap="round" style={{ transition:"stroke-dashoffset 0.9s cubic-bezier(.4,0,.2,1)" }} />
    </svg>
  );
};

const Av = ({ initials, color, size=36 }) => (
  <div style={{ width:size, height:size, borderRadius:"50%", background:color+"25", border:`1.5px solid ${color}40`,
    display:"flex", alignItems:"center", justifyContent:"center", fontSize:size*0.31, fontWeight:600,
    color, flexShrink:0, letterSpacing:"0.03em", fontFamily:"'Outfit',sans-serif" }}>
    {initials}
  </div>
);

const Cover = ({ cover, width=56, height=84, radius=6 }) => {
  const fg = cover.fg;
  const shapes = {
    arc: <circle cx="40" cy="55" r="24" fill="none" stroke={fg} strokeWidth="2.5" opacity="0.45"/>,
    lines: <>{[75,63,51].map((y,i)=><line key={y} x1="14" y1={y} x2={[66,54,60][i]} y2={y} stroke={fg} strokeWidth="1.5" opacity={[0.45,0.3,0.2][i]}/>)}</>,
    grid: <>{[38,52,66].map(y=><line key={y} x1="14" y1={y} x2="66" y2={y} stroke={fg} strokeWidth="1" opacity="0.25"/>)}{[26,42,58].map(x=><line key={x} x1={x} y1="28" x2={x} y2="82" stroke={fg} strokeWidth="1" opacity="0.15"/>)}</>,
    diamond: <polygon points="40,22 60,48 40,74 20,48" fill="none" stroke={fg} strokeWidth="2" opacity="0.4"/>,
    wave: <path d="M14 52 Q27 36 40 52 Q53 68 66 52" fill="none" stroke={fg} strokeWidth="2.5" opacity="0.5"/>,
    circle: <><circle cx="40" cy="47" r="19" fill={fg} opacity="0.09"/><circle cx="40" cy="47" r="12" fill="none" stroke={fg} strokeWidth="1.5" opacity="0.35"/></>,
  };
  return (
    <div style={{ width, height, borderRadius:radius, overflow:"hidden", flexShrink:0, position:"relative" }}>
      <svg viewBox="0 0 80 120" width={width} height={height} style={{ background:cover.bg, display:"block" }}>
        <circle cx="40" cy="22" r="2.5" fill={fg} opacity="0.35"/>
        {shapes[cover.shape]}
      </svg>
    </div>
  );
};

const Stars = ({ n, size=11 }) => (
  <div style={{ display:"flex", gap:1 }}>
    {[1,2,3,4,5].map(s=><span key={s} style={{ fontSize:size, color: s<=n ? C.gold : C.border }}>★</span>)}
  </div>
);

const SectionHead = ({ title, action, onAction }) => (
  <div style={{ display:"flex", justifyContent:"space-between", alignItems:"baseline", marginBottom:14 }}>
    <h2 style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:20, fontWeight:500, color:C.ink }}>{title}</h2>
    {action && <button onClick={onAction} style={{ fontSize:13, color:C.sage, fontWeight:500, background:"none", border:"none", cursor:"pointer" }}>{action}</button>}
  </div>
);

// ── Home ─────────────────────────────────────────────────────────
function HomeScreen() {
  const primary = BOOKS.find(b=>b.shelf==="reading");
  return (
    <div style={{ padding:"24px 20px 0" }}>
      <div style={{ display:"flex", justifyContent:"space-between", alignItems:"flex-start", marginBottom:28 }}>
        <div>
          <p style={{ fontSize:12, color:C.inkMuted, letterSpacing:"0.08em", textTransform:"uppercase", marginBottom:5 }}>Thursday, May 28</p>
          <h1 style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:30, fontWeight:500, color:C.ink, lineHeight:1.15 }}>Good morning,<br/>Aria</h1>
        </div>
        <div style={{ background:C.sageBg, borderRadius:24, padding:"7px 12px", display:"flex", alignItems:"center", gap:6, marginTop:6 }}>
          <Flame size={14} color={C.sageDark} strokeWidth={2.5}/>
          <span style={{ fontSize:13, fontWeight:600, color:C.sageDark }}>12 day streak</span>
        </div>
      </div>

      {primary && (
        <div style={{ background:C.paper, borderRadius:18, padding:20, marginBottom:22, boxShadow:C.shadow, border:`0.5px solid ${C.border}` }}>
          <p style={{ fontSize:11, letterSpacing:"0.09em", textTransform:"uppercase", color:C.inkMuted, marginBottom:14, fontWeight:600 }}>Currently Reading</p>
          <div style={{ display:"flex", gap:16, alignItems:"flex-start" }}>
            <Cover cover={primary.cover} width={64} height={96} radius={8}/>
            <div style={{ flex:1, minWidth:0 }}>
              <h3 style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:19, fontWeight:600, color:C.ink, lineHeight:1.25, marginBottom:3 }}>{primary.title}</h3>
              <p style={{ fontSize:13, color:C.inkSub, marginBottom:16 }}>{primary.author}</p>
              <div style={{ display:"flex", alignItems:"center", gap:14 }}>
                <div style={{ position:"relative" }}>
                  <Ring pct={primary.progress} size={56} sw={4.5}/>
                  <span style={{ position:"absolute", inset:0, display:"flex", alignItems:"center", justifyContent:"center",
                    fontSize:13, fontWeight:600, color:C.ink, transform:"rotate(90deg)" }}>{primary.progress}%</span>
                </div>
                <div>
                  <p style={{ fontSize:22, fontWeight:600, color:C.ink, lineHeight:1, fontFamily:"'Cormorant Garamond',serif" }}>{primary.pagesRead}</p>
                  <p style={{ fontSize:12, color:C.inkMuted, marginTop:2 }}>of {primary.pages} pages</p>
                  <p style={{ fontSize:12, color:C.sage, marginTop:5, fontWeight:500 }}>≈ 48 min left today</p>
                </div>
              </div>
            </div>
          </div>
          <div style={{ marginTop:16, height:3.5, background:C.sageBg, borderRadius:4, overflow:"hidden" }}>
            <div style={{ width:`${primary.progress}%`, height:"100%", background:C.sage, borderRadius:4, transition:"width 1.2s ease" }}/>
          </div>
        </div>
      )}

      <div style={{ marginBottom:22 }}>
        <SectionHead title="Friend Activity" action="See all"/>
        <div style={{ display:"flex", flexDirection:"column", gap:10 }}>
          {FEED.map(item=>(
            <div key={item.id} style={{ background:C.paper, borderRadius:14, padding:"14px 16px", border:`0.5px solid ${C.border}`, boxShadow:"0 1px 6px rgba(28,26,23,0.04)" }}>
              <div style={{ display:"flex", gap:12, alignItems:"flex-start" }}>
                <Av initials={item.initials} color={item.color} size={34}/>
                <div style={{ flex:1, minWidth:0 }}>
                  <div style={{ display:"flex", justifyContent:"space-between", marginBottom:3 }}>
                    <span style={{ fontSize:14, fontWeight:600, color:C.ink }}>{item.user}</span>
                    <span style={{ fontSize:11, color:C.inkMuted }}>{item.time}</span>
                  </div>
                  {item.action==="finished" && <p style={{ fontSize:13, color:C.inkSub }}>Finished <span style={{ color:C.ink, fontWeight:500 }}>{item.book}</span> ✓</p>}
                  {item.action==="quote" && (
                    <>
                      <p style={{ fontSize:11, color:C.inkMuted, marginBottom:7 }}>Highlighted in {item.book}</p>
                      <p style={{ fontSize:13, color:C.ink, fontStyle:"italic", lineHeight:1.55, borderLeft:`3px solid ${C.gold}`, background:C.goldBg, padding:"8px 10px", borderRadius:"0 8px 8px 0" }}>{item.quote}</p>
                    </>
                  )}
                  {item.action==="progress" && (
                    <div>
                      <p style={{ fontSize:13, color:C.inkSub, marginBottom:8 }}>is <strong style={{ color:C.ink }}>{item.progress}%</strong> through <em style={{ color:C.inkSub }}>{item.book}</em></p>
                      <div style={{ height:3, background:C.border, borderRadius:3 }}><div style={{ width:`${item.progress}%`, height:"100%", background:item.color, borderRadius:3 }}/></div>
                    </div>
                  )}
                  {item.action==="review" && (
                    <>
                      <p style={{ fontSize:13, color:C.inkSub, marginBottom:5 }}>Reviewed <span style={{ color:C.ink, fontWeight:500 }}>{item.book}</span></p>
                      <Stars n={item.rating}/>
                      <p style={{ fontSize:13, color:C.inkSub, fontStyle:"italic", marginTop:5 }}>"{item.review}"</p>
                    </>
                  )}
                </div>
              </div>
            </div>
          ))}
        </div>
      </div>

      <div style={{ marginBottom:24 }}>
        <SectionHead title="Suggested for you"/>
        <div style={{ display:"flex", gap:14, overflowX:"auto", paddingBottom:8, scrollbarWidth:"none" }}>
          {BOOKS.filter(b=>b.shelf==="want").map(b=>(
            <div key={b.id} style={{ flexShrink:0, width:96, cursor:"pointer" }}>
              <Cover cover={b.cover} width={96} height={144} radius={8}/>
              <p style={{ fontSize:12, fontWeight:600, color:C.ink, marginTop:8, lineHeight:1.3 }}>{b.title}</p>
              <p style={{ fontSize:11, color:C.inkMuted, marginTop:2 }}>{b.author}</p>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}

// ── Library ───────────────────────────────────────────────────────
function LibraryScreen() {
  const [shelf, setShelf] = useState("reading");
  const tabs = [
    { id:"reading", label:"Reading", n:BOOKS.filter(b=>b.shelf==="reading").length },
    { id:"want", label:"Want to Read", n:BOOKS.filter(b=>b.shelf==="want").length },
    { id:"finished", label:"Finished", n:BOOKS.filter(b=>b.shelf==="finished").length },
    { id:"dnf", label:"DNF", n:1 },
  ];
  const visible = BOOKS.filter(b=>b.shelf===shelf);
  return (
    <div style={{ padding:"24px 20px 0" }}>
      <div style={{ marginBottom:22 }}>
        <h1 style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:30, fontWeight:500, color:C.ink, marginBottom:4 }}>My Library</h1>
        <p style={{ fontSize:13, color:C.inkMuted }}>47 books read · 12 to read</p>
      </div>
      <div style={{ display:"flex", gap:8, marginBottom:20, overflowX:"auto", scrollbarWidth:"none", paddingBottom:4 }}>
        {tabs.map(t=>(
          <button key={t.id} onClick={()=>setShelf(t.id)} style={{ flexShrink:0, padding:"8px 14px", borderRadius:24, border:"none", cursor:"pointer",
            fontFamily:"'Outfit',sans-serif", fontSize:13, fontWeight: shelf===t.id ? 600 : 400,
            background: shelf===t.id ? C.ink : C.paper, color: shelf===t.id ? C.cream : C.inkSub,
            boxShadow: shelf===t.id ? "none" : `0 0 0 0.5px ${C.borderMed}`, transition:"all 0.2s ease" }}>
            {t.label} <span style={{ opacity:0.5 }}>{t.n}</span>
          </button>
        ))}
      </div>
      <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:16 }}>
        <span style={{ fontSize:13, color:C.inkMuted }}>{visible.length} books</span>
        <button style={{ fontSize:13, color:C.sage, fontWeight:500, background:"none", border:"none", cursor:"pointer" }}>Sort: Date added ↓</button>
      </div>
      {visible.length > 0 ? (
        <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:14 }}>
          {visible.map(book=>(
            <div key={book.id} style={{ background:C.paper, borderRadius:14, padding:14, border:`0.5px solid ${C.border}`, cursor:"pointer", boxShadow:"0 2px 8px rgba(28,26,23,0.05)" }}>
              <div style={{ marginBottom:10, borderRadius:8, overflow:"hidden" }}>
                <svg viewBox="0 0 80 120" width="100%" style={{ display:"block", background:book.cover.bg, borderRadius:8 }}>
                  <circle cx="40" cy="22" r="2.5" fill={book.cover.fg} opacity="0.35"/>
                  {book.cover.shape==="arc" && <circle cx="40" cy="55" r="24" fill="none" stroke={book.cover.fg} strokeWidth="2.5" opacity="0.45"/>}
                  {book.cover.shape==="lines" && <>{[75,63,51].map((y,i)=><line key={y} x1="14" y1={y} x2={[66,54,60][i]} y2={y} stroke={book.cover.fg} strokeWidth="1.5" opacity={[0.45,0.3,0.2][i]}/>)}</>}
                  {book.cover.shape==="grid" && <>{[38,52,66].map(y=><line key={y} x1="14" y1={y} x2="66" y2={y} stroke={book.cover.fg} strokeWidth="1" opacity="0.25"/>)}</>}
                  {book.cover.shape==="diamond" && <polygon points="40,22 60,48 40,74 20,48" fill="none" stroke={book.cover.fg} strokeWidth="2" opacity="0.4"/>}
                  {book.cover.shape==="wave" && <path d="M14 52 Q27 36 40 52 Q53 68 66 52" fill="none" stroke={book.cover.fg} strokeWidth="2.5" opacity="0.5"/>}
                  {book.cover.shape==="circle" && <circle cx="40" cy="47" r="19" fill={book.cover.fg} opacity="0.09"/>}
                </svg>
              </div>
              <p style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:15, fontWeight:600, color:C.ink, lineHeight:1.3, marginBottom:2 }}>{book.title}</p>
              <p style={{ fontSize:11, color:C.inkMuted, marginBottom: (book.progress>0&&book.progress<100)||book.rating ? 8 : 0 }}>{book.author}</p>
              {book.progress>0 && book.progress<100 && (
                <div>
                  <div style={{ height:2.5, background:C.sageBg, borderRadius:2 }}><div style={{ width:`${book.progress}%`, height:"100%", background:C.sage, borderRadius:2 }}/></div>
                  <p style={{ fontSize:10, color:C.inkMuted, marginTop:3 }}>{book.progress}% complete</p>
                </div>
              )}
              {book.rating && <div style={{ marginTop:4 }}><Stars n={book.rating} size={10}/></div>}
            </div>
          ))}
        </div>
      ) : (
        <div style={{ textAlign:"center", padding:"60px 20px", color:C.inkMuted }}>
          <p style={{ fontSize:36, marginBottom:12 }}>📚</p>
          <p style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:20, color:C.inkSub }}>Nothing here yet</p>
          <p style={{ fontSize:13, marginTop:6 }}>Books you abandon will appear here — no judgment.</p>
        </div>
      )}
      <div style={{ height:24 }}/>
    </div>
  );
}

// ── Discover ──────────────────────────────────────────────────────
function DiscoverScreen() {
  const [mood, setMood] = useState(null);
  return (
    <div style={{ padding:"24px 20px 0" }}>
      <div style={{ marginBottom:22 }}>
        <h1 style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:30, fontWeight:500, color:C.ink, marginBottom:4 }}>Discover</h1>
        <p style={{ fontSize:13, color:C.inkMuted }}>Find your next favorite book</p>
      </div>
      <div style={{ position:"relative", marginBottom:24 }}>
        <Search size={15} color={C.inkMuted} style={{ position:"absolute", left:14, top:"50%", transform:"translateY(-50%)" }}/>
        <input placeholder="Books, authors, genres, moods…" style={{ width:"100%", padding:"12px 16px 12px 40px", borderRadius:12,
          border:`0.5px solid ${C.borderMed}`, background:C.paper, fontFamily:"'Outfit',sans-serif", fontSize:14,
          color:C.ink, outline:"none", boxSizing:"border-box" }}/>
      </div>

      <div style={{ marginBottom:26 }}>
        <SectionHead title="How are you feeling?"/>
        <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:10 }}>
          {MOODS.map(m=>(
            <button key={m.id} onClick={()=>setMood(mood===m.id?null:m.id)} style={{ padding:"14px 12px", borderRadius:12,
              border:`0.5px solid ${mood===m.id ? m.text+"44" : C.border}`, background: mood===m.id ? m.bg : C.paper,
              cursor:"pointer", textAlign:"left", transition:"all 0.2s ease", fontFamily:"'Outfit',sans-serif" }}>
              <div style={{ fontSize:20, marginBottom:4 }}>{m.icon}</div>
              <p style={{ fontSize:13, fontWeight:600, color:m.text, marginBottom:1 }}>{m.label}</p>
              <p style={{ fontSize:11, color:C.inkMuted }}>{m.desc}</p>
            </button>
          ))}
        </div>
        {mood && (
          <div style={{ marginTop:12, padding:"12px 14px", background:C.sageBg, borderRadius:10, border:`0.5px solid ${C.sage}22` }}>
            <p style={{ fontSize:13, color:C.sageDark, fontWeight:500 }}>✨ Curating {MOODS.find(m2=>m2.id===mood)?.label.toLowerCase()} reads for you…</p>
          </div>
        )}
      </div>

      <div style={{ marginBottom:26 }}>
        <div style={{ display:"flex", justifyContent:"space-between", alignItems:"baseline", marginBottom:14 }}>
          <h2 style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:20, fontWeight:500, color:C.ink }}>Trending this week</h2>
          <span style={{ fontSize:11, color:C.inkMuted }}>Updated daily</span>
        </div>
        {BOOKS.slice(0,4).map((b,i)=>(
          <div key={b.id} style={{ display:"flex", gap:14, alignItems:"center", padding:"12px 0", borderBottom: i<3 ? `0.5px solid ${C.border}` : "none" }}>
            <span style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:22, fontWeight:500, color:C.border, width:22, textAlign:"center", flexShrink:0 }}>{i+1}</span>
            <Cover cover={b.cover} width={42} height={62} radius={5}/>
            <div style={{ flex:1, minWidth:0 }}>
              <p style={{ fontSize:14, fontWeight:600, color:C.ink, lineHeight:1.3 }}>{b.title}</p>
              <p style={{ fontSize:12, color:C.inkMuted, marginTop:2 }}>{b.author}</p>
            </div>
            <span style={{ fontSize:11, background:C.sageBg, color:C.sageDark, padding:"4px 9px", borderRadius:20, fontWeight:600, flexShrink:0 }}>+{[847,634,521,489][i]}</span>
          </div>
        ))}
      </div>

      <div style={{ marginBottom:24 }}>
        <SectionHead title="Curated collections"/>
        {[
          { title:"Books that broke the internet in 2024", icon:"🌐", n:24 },
          { title:"Quiet books for loud times", icon:"🌿", n:18 },
          { title:"Unreliable narrators done right", icon:"🎭", n:31 },
          { title:"Books that feel like a warm hug", icon:"🫂", n:22 },
        ].map((c,i)=>(
          <div key={i} style={{ padding:"14px 16px", marginBottom:10, background:C.paper, borderRadius:12,
            border:`0.5px solid ${C.border}`, cursor:"pointer", display:"flex", alignItems:"center", justifyContent:"space-between" }}>
            <div style={{ display:"flex", gap:12, alignItems:"center" }}>
              <span style={{ fontSize:22 }}>{c.icon}</span>
              <div>
                <p style={{ fontSize:13, fontWeight:500, color:C.ink, lineHeight:1.35 }}>{c.title}</p>
                <p style={{ fontSize:11, color:C.inkMuted, marginTop:2 }}>{c.n} books</p>
              </div>
            </div>
            <ChevronRight size={16} color={C.inkMuted}/>
          </div>
        ))}
      </div>
    </div>
  );
}

// ── Community ──────────────────────────────────────────────────────
function CommunityScreen() {
  const [invite, setInvite] = useState(true);
  const friends = [
    { i:"MK", c:C.terra, name:"Maya K.", reading:"Tomorrow, and Tomorrow", goal:"28/30", compat:94 },
    { i:"JR", c:C.mauve, name:"James R.", reading:"Dune Messiah", goal:"15/20", compat:87 },
    { i:"PS", c:C.sage, name:"Priya S.", reading:"The God of Small Things", goal:"22/24", compat:91 },
    { i:"LT", c:C.gold, name:"Leo T.", reading:"Pachinko", goal:"18/24", compat:78 },
  ];
  return (
    <div style={{ padding:"24px 20px 0" }}>
      <div style={{ marginBottom:22 }}>
        <h1 style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:30, fontWeight:500, color:C.ink, marginBottom:4 }}>Community</h1>
        <p style={{ fontSize:13, color:C.inkMuted }}>Reading together</p>
      </div>

      {invite && (
        <div style={{ background:C.terraBg, borderRadius:16, padding:16, marginBottom:22, border:`0.5px solid ${C.terra}22` }}>
          <div style={{ display:"flex", gap:12, alignItems:"center", marginBottom:12 }}>
            <Av initials="MK" color={C.terra} size={38}/>
            <div>
              <p style={{ fontSize:14, fontWeight:600, color:C.ink }}>Maya K. invited you</p>
              <p style={{ fontSize:13, color:C.inkSub, marginTop:1 }}>Buddy read: <em>The Sympathizer</em></p>
            </div>
          </div>
          <div style={{ display:"flex", gap:8 }}>
            <button style={{ flex:1, padding:"9px", borderRadius:10, background:C.terra, color:"white", border:"none", fontSize:13, fontWeight:600, cursor:"pointer" }}
              onClick={()=>setInvite(false)}>Accept</button>
            <button style={{ flex:1, padding:"9px", borderRadius:10, background:"transparent", color:C.inkSub,
              border:`0.5px solid ${C.borderMed}`, fontSize:13, cursor:"pointer" }} onClick={()=>setInvite(false)}>Decline</button>
          </div>
        </div>
      )}

      <div style={{ marginBottom:26 }}>
        <div style={{ display:"flex", justifyContent:"space-between", alignItems:"baseline", marginBottom:14 }}>
          <h2 style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:20, fontWeight:500, color:C.ink }}>Your Circles</h2>
          <button style={{ background:"none", border:"none", cursor:"pointer", color:C.sage, fontSize:13, fontWeight:500, display:"flex", alignItems:"center", gap:4 }}>
            <Plus size={13}/> Create
          </button>
        </div>
        {[
          { name:"Midnight Readers", members:6, book:"The Remains of the Day", progress:55, active:true, avs:["MK","JR","PS"] },
          { name:"Sci-Fi Saturdays", members:4, book:"Exhalation", progress:78, active:false, avs:["LT","AM"] },
        ].map((circle,i)=>(
          <div key={i} style={{ background:C.paper, borderRadius:14, padding:16, marginBottom:12,
            border:`0.5px solid ${circle.active ? C.sage+"33" : C.border}`,
            boxShadow: circle.active ? `0 0 0 1px ${C.sage}15` : "none" }}>
            <div style={{ display:"flex", justifyContent:"space-between", alignItems:"flex-start", marginBottom:12 }}>
              <div>
                <p style={{ fontSize:15, fontWeight:600, color:C.ink }}>{circle.name}</p>
                <p style={{ fontSize:12, color:C.inkMuted, marginTop:2 }}>{circle.members} members · <em style={{ color:C.inkSub }}>{circle.book}</em></p>
              </div>
              {circle.active && <span style={{ fontSize:10, background:C.sageBg, color:C.sageDark, padding:"4px 9px", borderRadius:20, fontWeight:600 }}>Active</span>}
            </div>
            <div style={{ display:"flex", alignItems:"center", gap:10 }}>
              <div style={{ display:"flex" }}>
                {circle.avs.map((a,j)=>(
                  <div key={j} style={{ width:26, height:26, borderRadius:"50%", border:`2px solid ${C.paper}`,
                    background:[C.terra,C.mauve,C.sage,C.gold][j%4]+"30", display:"flex", alignItems:"center", justifyContent:"center",
                    fontSize:9, fontWeight:700, color:[C.terra,C.mauve,C.sage,C.gold][j%4],
                    marginLeft: j>0 ? -8 : 0, zIndex: circle.avs.length-j, position:"relative" }}>{a}</div>
                ))}
              </div>
              <div style={{ flex:1, height:3, background:C.border, borderRadius:3 }}>
                <div style={{ width:`${circle.progress}%`, height:"100%", background:C.sage, borderRadius:3 }}/>
              </div>
              <span style={{ fontSize:12, color:C.inkSub, fontWeight:500 }}>{circle.progress}%</span>
            </div>
          </div>
        ))}
      </div>

      <div style={{ marginBottom:24 }}>
        <SectionHead title="Friends" action="Find friends"/>
        {friends.map((f,i)=>(
          <div key={i} style={{ display:"flex", gap:12, alignItems:"center", padding:"12px 0",
            borderBottom: i<friends.length-1 ? `0.5px solid ${C.border}` : "none" }}>
            <Av initials={f.i} color={f.c} size={40}/>
            <div style={{ flex:1, minWidth:0 }}>
              <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center" }}>
                <span style={{ fontSize:14, fontWeight:600, color:C.ink }}>{f.name}</span>
                <span style={{ fontSize:11, background:C.sageBg, color:C.sageDark, padding:"3px 9px", borderRadius:20, fontWeight:600 }}>{f.compat}% match</span>
              </div>
              <p style={{ fontSize:12, color:C.inkMuted, marginTop:2 }}>Reading: <em style={{ color:C.inkSub }}>{f.reading}</em></p>
              <p style={{ fontSize:11, color:C.inkMuted, marginTop:1 }}>Goal: {f.goal} books this year</p>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

// ── Profile ────────────────────────────────────────────────────────
function ProfileScreen() {
  const read = 24, goal = 30;
  const genres = [
    { g:"Literary Fiction", pct:42, c:C.sage }, { g:"Speculative Fiction", pct:28, c:C.mauve },
    { g:"Historical Fiction", pct:18, c:C.terra }, { g:"Non-fiction", pct:12, c:C.gold },
  ];
  const badges = [
    { icon:"🔥", title:"On Fire", desc:"30-day streak", done:true },
    { icon:"⭐", title:"Curator", desc:"10 reviews written", done:true },
    { icon:"🌙", title:"Night Owl", desc:"Read past midnight", done:true },
    { icon:"📚", title:"Bookworm", desc:"Read 50 books", done:false },
    { icon:"🌍", title:"Globetrotter", desc:"10 countries set", done:false },
  ];
  return (
    <div style={{ padding:"24px 20px 0" }}>
      <div style={{ display:"flex", gap:16, alignItems:"flex-start", marginBottom:24 }}>
        <div style={{ width:70, height:70, borderRadius:"50%", background:`${C.sage}20`,
          border:`0.5px solid ${C.sage}30`, display:"flex", alignItems:"center", justifyContent:"center",
          fontSize:30, fontFamily:"'Cormorant Garamond',serif", fontWeight:500, color:C.sage, flexShrink:0 }}>A</div>
        <div style={{ paddingTop:6 }}>
          <h1 style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:26, fontWeight:500, color:C.ink, lineHeight:1.1 }}>Aria Monroe</h1>
          <p style={{ fontSize:13, color:C.inkMuted, marginTop:2 }}>@aria.reads · Detroit, MI</p>
          <p style={{ fontSize:13, color:C.inkSub, marginTop:6, lineHeight:1.55 }}>Reader of literary fiction & quiet books. Coffee and dog-eared pages.</p>
        </div>
      </div>

      <div style={{ display:"grid", gridTemplateColumns:"repeat(3,1fr)", gap:10, marginBottom:22 }}>
        {[{l:"Books read",v:"47"},{l:"This year",v:"24"},{l:"Following",v:"31"}].map(s=>(
          <div key={s.l} style={{ background:C.paper, borderRadius:12, padding:"12px 8px", textAlign:"center", border:`0.5px solid ${C.border}` }}>
            <p style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:26, fontWeight:500, color:C.ink, lineHeight:1 }}>{s.v}</p>
            <p style={{ fontSize:11, color:C.inkMuted, marginTop:4 }}>{s.l}</p>
          </div>
        ))}
      </div>

      <div style={{ background:C.paper, borderRadius:16, padding:20, marginBottom:18, border:`0.5px solid ${C.border}`, boxShadow:C.shadow }}>
        <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:12 }}>
          <h3 style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:18, fontWeight:500, color:C.ink }}>2025 Reading Goal</h3>
          <span style={{ fontSize:14, fontWeight:700, color:C.sage }}>{read}/{goal}</span>
        </div>
        <div style={{ height:8, background:C.sageBg, borderRadius:8, overflow:"hidden", marginBottom:8 }}>
          <div style={{ width:`${(read/goal)*100}%`, height:"100%", background:C.sage, borderRadius:8, transition:"width 1.2s ease" }}/>
        </div>
        <p style={{ fontSize:12, color:C.inkMuted }}>{goal-read} books to go · On track 🎯</p>
      </div>

      <div style={{ background:C.paper, borderRadius:16, padding:20, marginBottom:18, border:`0.5px solid ${C.border}`, boxShadow:C.shadow }}>
        <h3 style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:18, fontWeight:500, color:C.ink, marginBottom:16 }}>Books this year</h3>
        <ResponsiveContainer width="100%" height={110}>
          <AreaChart data={CHART} margin={{ top:4, right:4, bottom:0, left:-30 }}>
            <defs>
              <linearGradient id="grad" x1="0" y1="0" x2="0" y2="1">
                <stop offset="5%" stopColor={C.sage} stopOpacity={0.25}/>
                <stop offset="95%" stopColor={C.sage} stopOpacity={0.02}/>
              </linearGradient>
            </defs>
            <XAxis dataKey="m" tick={{ fill:C.inkMuted, fontSize:10 }} axisLine={false} tickLine={false}/>
            <YAxis tick={{ fill:C.inkMuted, fontSize:10 }} axisLine={false} tickLine={false}/>
            <Tooltip contentStyle={{ borderRadius:10, border:`0.5px solid ${C.border}`, fontSize:12, background:C.paper, color:C.ink }} formatter={(v)=>[`${v} books`]}/>
            <Area type="monotone" dataKey="n" stroke={C.sage} strokeWidth={2.5} fill="url(#grad)" dot={{ fill:C.sage, strokeWidth:0, r:3 }} activeDot={{ r:5 }}/>
          </AreaChart>
        </ResponsiveContainer>
      </div>

      <div style={{ background:C.paper, borderRadius:16, padding:20, marginBottom:18, border:`0.5px solid ${C.border}`, boxShadow:C.shadow }}>
        <h3 style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:18, fontWeight:500, color:C.ink, marginBottom:16 }}>Genre breakdown</h3>
        {genres.map(g=>(
          <div key={g.g} style={{ marginBottom:12 }}>
            <div style={{ display:"flex", justifyContent:"space-between", marginBottom:5 }}>
              <span style={{ fontSize:13, color:C.ink }}>{g.g}</span>
              <span style={{ fontSize:12, color:C.inkMuted }}>{g.pct}%</span>
            </div>
            <div style={{ height:4, background:C.border, borderRadius:4 }}><div style={{ width:`${g.pct}%`, height:"100%", background:g.c, borderRadius:4, transition:"width 1.2s ease" }}/></div>
          </div>
        ))}
      </div>

      <div style={{ marginBottom:28 }}>
        <h3 style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:18, fontWeight:500, color:C.ink, marginBottom:14 }}>Achievements</h3>
        <div style={{ display:"flex", gap:14, overflowX:"auto", paddingBottom:8, scrollbarWidth:"none" }}>
          {badges.map((b,i)=>(
            <div key={i} style={{ flexShrink:0, width:76, textAlign:"center", opacity: b.done ? 1 : 0.35 }}>
              <div style={{ width:52, height:52, borderRadius:14, margin:"0 auto 8px",
                background: b.done ? C.goldBg : C.cream, border:`0.5px solid ${b.done ? C.gold+"44" : C.border}`,
                display:"flex", alignItems:"center", justifyContent:"center", fontSize:24 }}>{b.icon}</div>
              <p style={{ fontSize:11, fontWeight:600, color:C.ink, lineHeight:1.2 }}>{b.title}</p>
              <p style={{ fontSize:10, color:C.inkMuted, marginTop:2, lineHeight:1.3 }}>{b.desc}</p>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}

// ── App shell ──────────────────────────────────────────────────────
const NAV = [
  { id:"home", label:"Home", Icon:Home },
  { id:"discover", label:"Discover", Icon:Compass },
  { id:"library", label:"Library", Icon:BookOpen },
  { id:"community", label:"Friends", Icon:Users },
  { id:"profile", label:"Profile", Icon:User },
];

export default function LunaraApp() {
  const [tab, setTab] = useState("home");
  const screens = { home:<HomeScreen/>, discover:<DiscoverScreen/>, library:<LibraryScreen/>, community:<CommunityScreen/>, profile:<ProfileScreen/> };
  return (
    <>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Outfit:wght@300;400;500;600&display=swap');
        *{box-sizing:border-box;-webkit-font-smoothing:antialiased;}
        body{margin:0;background:#F8F5F0;}
        input::placeholder{color:#ABA7A2;}
        ::-webkit-scrollbar{display:none;}
        button{-webkit-tap-highlight-color:transparent;font-family:'Outfit',sans-serif;}
      `}</style>
      <div style={{ fontFamily:"'Outfit',sans-serif", background:C.cream, minHeight:"100dvh", maxWidth:390, margin:"0 auto", position:"relative" }}>
        {/* Top bar */}
        <div style={{ position:"sticky", top:0, zIndex:50, background:C.cream+"EE",
          backdropFilter:"blur(10px)", padding:"13px 20px", borderBottom:`0.5px solid ${C.border}`,
          display:"flex", justifyContent:"space-between", alignItems:"center" }}>
          <span style={{ fontFamily:"'Cormorant Garamond',serif", fontSize:22, fontWeight:500, color:C.ink, letterSpacing:"-0.01em" }}>
            lunara <span style={{ fontSize:14, opacity:0.25 }}>🌙</span>
          </span>
          <div style={{ display:"flex", gap:4 }}>
            <button style={{ background:"none", border:"none", cursor:"pointer", padding:"6px", borderRadius:8, color:C.inkSub }}><Bell size={18}/></button>
            <button style={{ background:"none", border:"none", cursor:"pointer", padding:"6px", borderRadius:8, color:C.inkSub }}><Search size={18}/></button>
          </div>
        </div>

        {/* Content */}
        <div style={{ paddingBottom:80 }}>{screens[tab]}</div>

        {/* Bottom nav */}
        <div style={{ position:"fixed", bottom:0, left:"50%", transform:"translateX(-50%)", width:"100%", maxWidth:390,
          background:C.paper+"F8", backdropFilter:"blur(14px)", borderTop:`0.5px solid ${C.border}`,
          display:"flex", padding:"8px 0 10px", zIndex:100 }}>
          {NAV.map(({id,label,Icon})=>(
            <button key={id} onClick={()=>setTab(id)} style={{ flex:1, display:"flex", flexDirection:"column", alignItems:"center", gap:3,
              background:"none", border:"none", cursor:"pointer", padding:"3px 0", transition:"all 0.2s ease" }}>
              <div style={{ width:32, height:32, borderRadius:10, display:"flex", alignItems:"center", justifyContent:"center",
                background: tab===id ? C.sageBg : "transparent", transition:"background 0.2s ease" }}>
                <Icon size={18} strokeWidth={tab===id ? 2.5 : 1.75} color={tab===id ? C.sageDark : C.inkMuted}/>
              </div>
              <span style={{ fontSize:10, fontWeight: tab===id ? 600 : 400, color: tab===id ? C.sageDark : C.inkMuted,
                letterSpacing:"0.01em", lineHeight:1 }}>{label}</span>
            </button>
          ))}
        </div>
      </div>
    </>
  );
}
