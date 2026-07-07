"use client";

import React, { useState } from "react";

export default function DramaForum() {
  // 현재 활성화된 메인 탭 상태 ('reviews' | 'tickets' | 'community')
  const [activeTab, setActiveTab] = useState("reviews");
  
  // 인증 관련 상태 (로그인/회원가입 모달 제어 및 유저 상태)
  const [authModal, setAuthModal] = useState(null); // null | 'login' | 'signup'
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  const [userNickname, setUserNickname] = useState("");

  // 임시 회원가입 데이터 관리
  const [userId, setUserId] = useState("");
  const [userPw, setUserPw] = useState("");
  const [userNickInput, setUserNickInput] = useState("");

  // 샘플 연극/뮤지컬 데이터
  const [plays, setPlays] = useState([
    {
      id: 1,
      title: "오페라의 유령",
      category: "뮤지컬",
      image: "🎭",
      description: "파리 오페라 하우스 지하, 가면 뒤에 숨겨진 천재적인 음악가의 슬픈 사랑 이야기.",
      schedule: "2026.03.10 ~ 2026.08.31 | 샤롯데씨어터",
      price: "VIP석 170,000원 / R석 140,000원 / S석 110,000원",
      runningTime: "150분 (인터미션 20분 포함)",
      reviews: [
        { id: 1, author: "연극덕후", content: "마지막 크리스틴의 선택 장면은 볼 때마다 눈물나요. 지하 미궁 세트가 압도적입니다.", isSpoiler: true },
        { id: 2, author: "뮤지컬조아", content: "샹들리에 떨어지는 연출은 정말 역대급입니다. 음악이 귀에서 계속 맴도네요.", isSpoiler: false }
      ]
    },
    {
      id: 2,
      title: "레미제라블",
      category: "뮤지컬",
      image: "🇫🇷",
      description: "빵 한 조각을 훔친 죄로 수감된 장발장의 삶을 통해 인간의 구원과 은총을 그린 대서사시.",
      schedule: "2026.05.01 ~ 2026.10.15 | 블루스퀘어 신한카드홀",
      price: "VIP석 160,000원 / R석 130,000원 / S석 100,000원",
      runningTime: "180분 (인터미션 20분 포함)",
      reviews: [
        { id: 1, author: "리뷰어A", content: "장발장이 자베르를 살려주는 장면에서 정의와 자비의 본질을 보았습니다.", isSpoiler: true }
      ]
    },
    {
      id: 3,
      title: "고도를 기다리며",
      category: "연극",
      image: "⏳",
      description: "끝없는 기다림 속에서 인간 존재의 허무와 본질을 유쾌하면서도 날카롭게 파고드는 부조리극.",
      schedule: "2026.06.12 ~ 2026.07.26 | 국립극장 달오름극장",
      price: "R석 70,000원 / S석 50,000원 / A석 30,000원",
      runningTime: "110분 (인터미션 없음)",
      reviews: [
        { id: 1, author: "철학가", content: "결국 고도는 끝까지 오지 않지만, 그 기다림 자체가 우리의 삶을 대변하는 것 같습니다.", isSpoiler: true }
      ]
    }
  ]);

  const [selectedPlay, setSelectedPlay] = useState(plays[0]);
  
  // 후기 작성 폼 상태
  const [content, setContent] = useState("");
  const [isSpoilerReview, setIsSpoilerReview] = useState(false);
  const [revealedSpoilers, setRevealedSpoilers] = useState({});

  // 자유 커뮤니티 데이터 상태
  const [communityPosts, setCommunityPosts] = useState([
    { id: 1, title: "올해 라인업 중에서 인생 극 하나만 추천해주세요!", author: "티켓팅장인", date: "2026-07-07", likes: 24, replies: 12 },
    { id: 2, title: "샤롯데씨어터 중블 5열 시야 어떤가요? 가보신 분 계신가요?", author: "오페라유령대기조", date: "2026-07-06", likes: 8, replies: 5 }
  ]);
  const [newPostTitle, setNewPostTitle] = useState("");

  const toggleSpoiler = (reviewId) => {
    setRevealedSpoilers(prev => ({ ...prev, [reviewId]: !prev[reviewId] }));
  };

  // 로그인 / 회원가입 핸들러
  const handleAuthSubmit = (e) => {
    e.preventDefault();
    if (authModal === 'signup') {
      setUserNickname(userNickInput || "익명의 배우");
      alert("극론장에 오신 것을 환영합니다! 회원가입이 완료되었습니다.");
      setAuthModal('login');
    } else if (authModal === 'login') {
      setIsLoggedIn(true);
      if (!userNickname) setUserNickname("무대사랑");
      setAuthModal(null);
    }
  };

  const handleLogout = () => {
    setIsLoggedIn(false);
    setUserNickname("");
    setUserId(""); setUserPw(""); setUserNickInput("");
  };

  // 후기 제출 함수
  const handleSubmitReview = (e) => {
    e.preventDefault();
    if (!content.trim()) return;

    const newReview = {
      id: selectedPlay.reviews.length + 1,
      author: isLoggedIn ? userNickname : "비회원 관객",
      content,
      isSpoiler: isSpoilerReview
    };

    const updatedPlays = plays.map(p => {
      if (p.id === selectedPlay.id) {
        return { ...p, reviews: [...p.reviews, newReview] };
      }
      return p;
    });

    setPlays(updatedPlays);
    setSelectedPlay(updatedPlays.find(p => p.id === selectedPlay.id));
    setContent(""); setIsSpoilerReview(false);
  };

  // 커뮤니티 게시글 제출 함수
  const handleCreatePost = (e) => {
    e.preventDefault();
    if (!newPostTitle.trim()) return;

    const newPost = {
      id: communityPosts.length + 1,
      title: newPostTitle,
      author: isLoggedIn ? userNickname : "익명 관객",
      date: new Date().toISOString().split('T')[0],
      likes: 0,
      replies: 0
    };

    setCommunityPosts([newPost, ...communityPosts]);
    setNewPostTitle("");
  };

  return (
    <div className="min-h-screen bg-neutral-950 text-neutral-100 font-sans selection:bg-amber-500 selection:text-black relative overflow-x-hidden">
      
      {/* 🎭 극장 핀조명(Spotlight) 시각 효과 극대화 */}
      <div className="absolute top-0 left-1/4 w-[600px] h-[600px] bg-amber-500/10 rounded-full blur-[140px] pointer-events-none mix-blend-screen" />
      <div className="absolute top-0 right-1/4 w-[500px] h-[500px] bg-purple-600/5 rounded-full blur-[160px] pointer-events-none mix-blend-screen" />
      <div className="absolute top-0 left-1/2 -translate-x-1/2 w-[2px] h-[300px] bg-gradient-to-b from-amber-400/20 via-amber-500/5 to-transparent blur-[2px] pointer-events-none" />

      {/* 헤더 섹션 */}
      <header className="relative border-b border-neutral-900 bg-neutral-950/80 backdrop-blur-md sticky top-0 z-40">
        <div className="max-w-6xl mx-auto px-6 h-20 flex items-center justify-between">
          
          {/* 로고 */}
          <div className="flex items-center gap-3 cursor-pointer" onClick={() => setActiveTab("reviews")}>
            <span className="text-3xl filter drop-shadow-[0_0_8px_rgba(245,158,11,0.5)]">🎭</span>
            <h1 className="text-2xl font-black tracking-widest bg-gradient-to-r from-amber-400 via-orange-400 to-amber-200 bg-clip-text text-transparent">
              극론장
            </h1>
          </div>
          
          {/* 네비게이션 */}
          <nav className="hidden md:flex gap-8 text-sm font-semibold tracking-wide">
            <button onClick={() => setActiveTab("reviews")} className={`pb-1 transition ${activeTab === "reviews" ? "text-amber-400 border-b-2 border-amber-400" : "text-neutral-400 hover:text-neutral-200"}`}>공연작 후기</button>
            <button onClick={() => setActiveTab("tickets")} className={`pb-1 transition ${activeTab === "tickets" ? "text-amber-400 border-b-2 border-amber-400" : "text-neutral-400 hover:text-neutral-200"}`}>예매 정보</button>
            <button onClick={() => setActiveTab("community")} className={`pb-1 transition ${activeTab === "community" ? "text-amber-400 border-b-2 border-amber-400" : "text-neutral-400 hover:text-neutral-200"}`}>커뮤니티</button>
          </nav>

          {/* 🔐 로그인 / 유저 상태 영역 */}
          <div className="flex items-center gap-4 text-xs">
            {isLoggedIn ? (
              <div className="flex items-center gap-3 bg-neutral-900 px-4 py-2 rounded-full border border-neutral-800">
                <span className="text-neutral-400"><strong className="text-amber-400">{userNickname}</strong> 배우님</span>
                <button onClick={handleLogout} className="text-neutral-500 hover:text-red-400 transition font-medium">로그아웃</button>
              </div>
            ) : (
              <div className="flex items-center gap-2">
                <button onClick={() => setAuthModal('login')} className="px-4 py-2 text-neutral-300 hover:text-white font-medium transition">로그인</button>
                <button onClick={() => setAuthModal('signup')} className="px-4 py-2 bg-neutral-800 hover:bg-neutral-700 text-amber-400 font-bold rounded-lg transition border border-neutral-700">회원가입</button>
              </div>
            )}
          </div>
        </div>
      </header>

      {/* 메인 레이아웃 */}
      <main className="relative max-w-6xl mx-auto px-6 py-12 grid grid-cols-1 lg:grid-cols-3 gap-8">
        
        {/* 왼쪽: 극장 브로슈어 스타일 작품 리스트 */}
        {activeTab !== "community" && (
          <section className="lg:col-span-1 space-y-4">
            <h2 className="text-xs font-bold tracking-widest text-neutral-500 pl-1 uppercase">NOW ON STAGE</h2>
            <div className="space-y-3">
              {plays.map((play) => (
                <button
                  key={play.id}
                  onClick={() => setSelectedPlay(play)}
                  className={`w-full text-left p-4 rounded-xl border transition-all duration-300 flex items-center gap-4 relative overflow-hidden ${
                    selectedPlay.id === play.id
                      ? "bg-neutral-900 border-amber-500/60 shadow-[0_0_20px_rgba(245,158,11,0.05)]"
                      : "bg-neutral-900/30 border-neutral-900 hover:border-neutral-800 hover:bg-neutral-900/60"
                  }`}
                >
                  <div className="w-12 h-12 rounded-lg bg-neutral-950 flex items-center justify-center text-2xl border border-neutral-800">
                    {play.image}
                  </div>
                  <div className="flex-1 min-w-0">
                    <span className="inline-block text-[9px] font-extrabold tracking-wider px-2 py-0.5 rounded bg-neutral-950 text-amber-400 border border-amber-500/20 mb-1">
                      {play.category}
                    </span>
                    <h3 className="font-bold text-neutral-200 truncate text-sm">{play.title}</h3>
                  </div>
                </button>
              ))}
            </div>
          </section>
        )}

        {/* 오른쪽 메인 공간 */}
        <section className={`${activeTab === "community" ? "lg:col-span-3" : "lg:col-span-2"} space-y-8`}>
          
          {/* TAB 1: 후기 */}
          {activeTab === "reviews" && (
            <>
              {/* 대형 무대 전광판 느낌의 헤드보드 */}
              <div className="p-8 rounded-2xl bg-gradient-to-br from-neutral-900 via-neutral-900 to-neutral-950 border border-neutral-800 relative overflow-hidden shadow-2xl">
                <div className="absolute -right-6 -bottom-6 text-9xl opacity-5 pointer-events-none">{selectedPlay.image}</div>
                <span className="text-[10px] font-bold text-amber-500 tracking-widest uppercase bg-amber-500/10 px-2 py-1 rounded">{selectedPlay.category}</span>
                <h2 className="text-3xl font-black mt-3 mb-4 text-white tracking-tight">{selectedPlay.title}</h2>
                <p className="text-neutral-400 leading-relaxed text-sm max-w-xl">{selectedPlay.description}</p>
              </div>

              {/* 후기 리스트 */}
              <div className="space-y-4">
                <h3 className="text-base font-bold text-neutral-400 tracking-wider uppercase flex items-center gap-2">
                  <span>AUDIENCE REVIEWS</span>
                  <span className="text-xs bg-neutral-900 border border-neutral-800 px-2 py-0.5 rounded-full text-amber-400">{selectedPlay.reviews.length}</span>
                </h3>

                <div className="space-y-3">
                  {selectedPlay.reviews.map((review) => {
                    const isHidden = review.isSpoiler && !revealedSpoilers[review.id];
                    return (
                      <div key={review.id} className={`p-5 rounded-xl border transition-all ${review.isSpoiler ? "bg-red-950/5 border-red-900/20" : "bg-neutral-900/40 border-neutral-900"}`}>
                        <div className="flex items-center justify-between mb-3">
                          <span className="font-bold text-xs text-neutral-400">{review.author}</span>
                          {review.isSpoiler && (
                            <div className="flex items-center gap-3">
                              <span className="text-[10px] font-extrabold text-red-400 bg-red-950/60 px-2 py-0.5 rounded border border-red-900/40 animate-pulse">⚠️ 스포일러 포함 문구</span>
                              <button onClick={() => toggleSpoiler(review.id)} className="text-xs text-neutral-500 hover:text-neutral-300 underline">{isHidden ? "리뷰 열기" : "숨기기"}</button>
                            </div>
                          )}
                        </div>
                        <p 
                          className={`text-sm leading-relaxed cursor-pointer ${isHidden ? "blur-md select-none text-transparent bg-neutral-900 rounded p-1" : "text-neutral-300"}`}
                          onClick={() => isHidden && toggleSpoiler(review.id)}
                        >
                          {isHidden ? "스포일러가 포함된 후기입니다. 클릭하면 해제됩니다." : review.content}
                        </p>
                      </div>
                    );
                  })}
                </div>
              </div>

              {/* 후기 작성 폼 */}
              <div className="p-6 rounded-2xl bg-neutral-900/60 border border-neutral-800 space-y-4">
                <div className="flex justify-between items-center">
                  <h4 className="text-sm font-bold text-neutral-300">커튼콜의 감동을 생생한 후기로 기록하세요</h4>
                  {!isLoggedIn && <span className="text-[11px] text-amber-500/70">💡 로그인하면 고유 닉네임으로 작성됩니다.</span>}
                </div>
                <form onSubmit={handleSubmitReview} className="space-y-4">
                  <textarea rows="3" placeholder={isLoggedIn ? `${userNickname} 배우님, 관람하신 극의 후기를 들려주세요.` : "작품에 대한 감상평을 적어주세요. 스포일러가 있다면 우측 체크박스를 꼭 눌러주세요."} value={content} onChange={(e) => setContent(e.target.value)} className="w-full bg-neutral-950 border border-neutral-800 rounded-xl p-4 text-sm focus:outline-none focus:border-amber-500 text-white resize-none" required />
                  <div className="flex justify-between items-center">
                    <label className="flex items-center gap-2 cursor-pointer select-none">
                      <input type="checkbox" checked={isSpoilerReview} onChange={(e) => setIsSpoilerReview(e.target.checked)} className="w-4 h-4 rounded accent-amber-500" />
                      <span className="text-xs text-neutral-400 font-semibold">⚠️ 후기에 스포일러 포함하기</span>
                    </label>
                    <button type="submit" className="bg-gradient-to-r from-amber-500 to-orange-500 text-neutral-950 font-black px-6 py-2.5 rounded-xl text-xs tracking-wider transition-all shadow-lg hover:brightness-110">후기 등록</button>
                  </div>
                </form>
              </div>
            </>
          )}

          {/* TAB 2: 예매 정보 */}
          {activeTab === "tickets" && (
            <div className="p-6 rounded-2xl bg-neutral-900/40 border border-neutral-800">
              <span className="text-[10px] font-bold text-amber-500 tracking-widest uppercase bg-amber-500/10 px-2 py-0.5 rounded">TICKET INFO</span>
              <h2 className="text-2xl font-black text-white mt-3 mb-6">{selectedPlay.title}</h2>
              <div className="space-y-4 text-sm border-t border-neutral-800/60 pt-4">
                <div className="flex pb-3 border-b border-neutral-900"><span className="w-24 text-neutral-500 font-bold">공연구간</span><span className="text-neutral-200 font-medium">{selectedPlay.schedule}</span></div>
                <div className="flex pb-3 border-b border-neutral-900"><span className="w-24 text-neutral-500 font-bold">공연시간</span><span className="text-neutral-300">{selectedPlay.runningTime}</span></div>
                <div className="flex pb-3 border-b border-neutral-900"><span className="w-24 text-neutral-500 font-bold">좌석 등급</span><span className="text-amber-400 font-mono">{selectedPlay.price}</span></div>
              </div>
              <div className="mt-8 flex gap-3">
                <button className="flex-1 py-3.5 bg-gradient-to-r from-amber-500 to-orange-600 text-black font-black rounded-xl text-xs tracking-widest uppercase transition shadow-lg shadow-amber-500/5">인터파크 예매 페이지 열기</button>
                <button className="px-5 py-3.5 bg-neutral-800 text-neutral-300 font-bold rounded-xl text-xs transition border border-neutral-700">배치도</button>
              </div>
            </div>
          )}

          {/* TAB 3: 커뮤니티 */}
          {activeTab === "community" && (
            <div className="space-y-6">
              <div className="p-5 rounded-2xl bg-neutral-900/40 border border-neutral-800">
                <form onSubmit={handleCreatePost} className="flex gap-3">
                  <input type="text" placeholder={isLoggedIn ? `${userNickname} 배우님, 자유롭게 소통해보세요!` : "로그인 없이도 자유롭게 글을 작성할 수 있습니다."} value={newPostTitle} onChange={(e) => setNewPostTitle(e.target.value)} className="flex-1 bg-neutral-950 border border-neutral-800 rounded-xl px-4 py-2.5 text-sm text-white focus:outline-none focus:border-amber-500" required />
                  <button type="submit" className="bg-amber-500 text-neutral-950 font-black px-6 py-2.5 rounded-xl text-xs transition tracking-wide shrink-0">게시</button>
                </form>
              </div>
              <div className="border border-neutral-900 rounded-xl bg-neutral-900/10 overflow-hidden">
                {communityPosts.map((post) => (
                  <div key={post.id} className="flex items-center justify-between px-6 py-4 border-b border-neutral-900 hover:bg-neutral-900/30 transition group cursor-pointer">
                    <div className="flex items-center gap-3"><span className="text-neutral-600 font-mono text-xs">{post.id}</span><span className="text-neutral-200 group-hover:text-amber-400 text-sm font-medium transition">{post.title}</span></div>
                    <div className="flex items-center gap-6 text-xs text-neutral-500"><span>{post.author}</span><span className="text-neutral-600">{post.date}</span></div>
                  </div>
                ))}
              </div>
            </div>
          )}

        </section>
      </main>

      {/* 🔐 로그인 / 회원가입 팝업 모달창 */}
      {authModal && (
        <div className="fixed inset-0 bg-black/80 backdrop-blur-sm flex items-center justify-center z-50">
          <div className="bg-neutral-900 border border-neutral-800 p-8 rounded-2xl w-full max-w-sm relative shadow-2xl">
            <div className="absolute top-0 left-1/2 -translate-x-1/2 w-32 h-[1px] bg-gradient-to-r from-transparent via-amber-500 to-transparent" />
            <h3 className="text-xl font-black tracking-wide text-center text-white mb-6">
              {authModal === 'login' ? '극장 입장 (로그인)' : '관객 등록 (회원가입)'}
            </h3>
            <form onSubmit={handleAuthSubmit} className="space-y-4">
              <div>
                <label className="block text-[11px] font-bold text-neutral-500 uppercase tracking-wider mb-1">아이디</label>
                <input type="text" value={userId} onChange={(e) => setUserId(e.target.value)} className="w-full bg-neutral-950 border border-neutral-800 rounded-xl px-4 py-2.5 text-sm focus:outline-none focus:border-amber-500 text-white" required />
              </div>
              <div>
                <label className="block text-[11px] font-bold text-neutral-500 uppercase tracking-wider mb-1">비밀번호</label>
                <input type="password" value={userPw} onChange={(e) => setUserPw(e.target.value)} className="w-full bg-neutral-950 border border-neutral-800 rounded-xl px-4 py-2.5 text-sm focus:outline-none focus:border-amber-500 text-white" required />
              </div>
              {authModal === 'signup' && (
                <div>
                  <label className="block text-[11px] font-bold text-neutral-500 uppercase tracking-wider mb-1">닉네임</label>
                  <input type="text" value={userNickInput} onChange={(e) => setUserNickInput(e.target.value)} placeholder="예: 무대위피에로" className="w-full bg-neutral-950 border border-neutral-800 rounded-xl px-4 py-2.5 text-sm focus:outline-none focus:border-amber-500 text-white" required />
                </div>
              )}
              <button type="submit" className="w-full py-3 bg-gradient-to-r from-amber-500 to-orange-500 text-neutral-950 font-black rounded-xl text-sm transition mt-2 shadow-md">
                {authModal === 'login' ? '무대 입장하기' : '가입 완료하기'}
              </button>
            </form>
            <div className="mt-4 text-center">
              <button 
                onClick={() => setAuthModal(authModal === 'login' ? 'signup' : 'login')}
                className="text-xs text-neutral-400 hover:text-amber-400 transition underline"
              >
                {authModal === 'login' ? '아직 계정이 없으신가요? 회원가입' : '이미 계정이 있으신가요? 로그인'}
              </button>
            </div>
            <button onClick={() => setAuthModal(null)} className="absolute top-4 right-4 text-neutral-500 hover:text-neutral-300 text-sm">✕</button>
          </div>
        </div>
      )}

    </div>
  );
}
