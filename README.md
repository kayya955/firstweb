<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2026战略复盘与规划 v1.1</title>
    <!-- 使用现代化的无衬线字体库 -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&family=Noto+Sans+SC:wght@300;400;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg: #F8F9FA;
            --slide-bg: #FFFFFF;
            --primary: #1A1A1A; /* 极致黑 */
            --accent: #B22222; /* 沉稳红 */
            --text-main: #333333;
            --text-sub: #555555;
            --border: #E5E5E5;
            --highlight: rgba(178, 34, 34, 0.05);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Inter', 'Noto Sans SC', sans-serif;
            background-color: #111;
            color: var(--text-main);
            height: 100vh;
            width: 100vw;
            overflow: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        /* 幻灯片容器 */
        .deck-container {
            width: 100%;
            height: 100%;
            position: relative;
            background: var(--bg);
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .slide {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            padding: 50px 70px; /* 调整边距以容纳更多内容 */
            opacity: 0;
            visibility: hidden;
            transform: translateY(20px);
            transition: all 0.6s cubic-bezier(0.23, 1, 0.32, 1);
            display: flex;
            flex-direction: column;
            background: var(--slide-bg);
            overflow-y: auto; /* 允许内容过多时滚动 */
        }

        .slide.active {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* 标题设计 */
        h1 {
            font-size: 2.2rem;
            font-weight: 700;
            letter-spacing: -1px;
            color: var(--primary);
            margin-bottom: 30px;
            position: relative;
            display: flex;
            align-items: center;
            border-bottom: 1px solid #eee;
            padding-bottom: 15px;
        }

        h1::before {
            content: '';
            width: 40px;
            height: 4px;
            background: var(--accent);
            position: absolute;
            bottom: -2px;
        }

        h2 {
            font-size: 1.6rem;
            font-weight: 600;
            color: var(--primary);
            margin-bottom: 20px;
        }

        h3 {
            font-size: 1.1rem;
            font-weight: 600;
            text-transform: uppercase;
            color: var(--accent);
            margin: 25px 0 15px 0;
            letter-spacing: 1px;
            border-left: 3px solid var(--accent);
            padding-left: 10px;
        }

        /* 文本内容 */
        p, li {
            font-size: 1.05rem; /* 稍微调小字体以容纳全量文本 */
            line-height: 1.6;
            color: var(--text-main);
            margin-bottom: 8px;
        }

        ul, ol {
            margin-left: 20px;
            margin-bottom: 15px;
        }

        li { margin-bottom: 8px; }

        strong { font-weight: 700; color: #000; }

        .highlight-bold {
            font-weight: 700;
            color: #000;
            background: linear-gradient(120deg, rgba(178, 34, 34, 0.1) 0%, rgba(178, 34, 34, 0.1) 100%);
            padding: 0 2px;
        }

        /* 布局组件 */
        .content-card {
            background: #FAFAFA;
            border: 1px solid var(--border);
            padding: 25px;
            border-radius: 4px;
            margin: 15px 0;
        }

        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 15px;
        }

        /* 时间线美化 */
        .timeline-container {
            border-left: 1px solid var(--border);
            margin-left: 10px;
            padding-left: 30px;
            position: relative;
        }

        .timeline-item {
            margin-bottom: 30px;
            position: relative;
        }

        .timeline-item::before {
            content: '';
            width: 10px;
            height: 10px;
            background: var(--accent);
            position: absolute;
            left: -35.5px;
            top: 6px;
            border-radius: 50%;
        }

        .stage-label {
            font-weight: 700;
            color: var(--primary);
            font-size: 1.1rem;
            margin-bottom: 5px;
        }

        .action-chip {
            display: inline-block;
            background: var(--primary);
            color: white;
            padding: 2px 8px;
            border-radius: 2px;
            font-size: 0.8rem;
            margin-right: 8px;
            margin-bottom: 5px;
            vertical-align: middle;
        }

        /* 封面 */
        .slide.cover {
            justify-content: center;
            align-items: flex-start;
            background: #111;
            color: white;
        }

        .slide.cover h1 {
            color: white;
            font-size: 4rem;
            border: none;
            margin-bottom: 10px;
            line-height: 1.2;
        }

        .slide.cover h1::before { display: none; }

        .slide.cover h2 {
            color: #888;
            font-weight: 300;
            font-size: 1.5rem;
            margin-bottom: 20px;
        }

        .meta-info {
            font-size: 1rem;
            color: #666;
            margin-top: 40px;
            border-top: 1px solid #333;
            padding-top: 20px;
            width: 100%;
        }

        /* 隐形按钮设计 */
        .download-btn {
            background: #111; /* 背景同色 */
            color: #111; /* 文字同色 */
            border: 1px solid #111; /* 边框同色 */
            padding: 12px 24px;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.3s;
            text-transform: uppercase;
            letter-spacing: 2px;
            user-select: none; /* 防止文字被选中暴露 */
            margin-top: 20px;
        }
        
        /* 品牌卡片设计 */
        .brand-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 20px;
            margin-top: 20px;
        }
        .brand-item {
            border: 1px solid var(--border);
            padding: 20px;
            border-radius: 8px;
            background: #fff;
            height: 100%;
        }
        .brand-tag {
            font-weight: 700;
            color: var(--accent);
            font-size: 0.9rem;
            margin-bottom: 10px;
            display: block;
        }

        /* 表格重塑 */
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
            font-size: 1rem;
        }

        th {
            text-align: left;
            padding: 12px;
            border-bottom: 2px solid var(--primary);
            color: var(--primary);
            font-weight: 700;
            background-color: #f0f0f0;
        }

        td {
            padding: 12px;
            border-bottom: 1px solid var(--border);
            vertical-align: middle;
        }

        .vs-grid {
            display: grid;
            grid-template-columns: 1fr 1px 1fr;
            gap: 40px;
            align-items: stretch;
        }

        .vs-divider {
            background: var(--border);
            width: 1px;
        }

        /* 导航与进度 */
        .nav-footer {
            position: fixed;
            bottom: 30px;
            right: 40px;
            display: flex;
            align-items: center;
            gap: 15px;
            z-index: 100;
        }

        .nav-btn {
            background: white;
            border: 1px solid var(--border);
            width: 40px;
            height: 40px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
            color: #333;
        }

        .nav-btn:hover {
            border-color: var(--primary);
            background: #f0f0f0;
        }

        .progress-indicator {
            position: fixed;
            top: 0;
            left: 0;
            height: 4px;
            background: var(--accent);
            z-index: 1000;
            transition: width 0.3s ease;
        }

        .slide-count {
            font-size: 0.9rem;
            color: #999;
            font-family: 'Inter';
        }

        @media print {
            .slide { position: relative; opacity: 1; visibility: visible; page-break-after: always; height: auto; overflow: visible; }
            body { overflow: auto; height: auto; display: block; background: white; }
            .nav-footer, .progress-indicator, .download-btn { display: none; }
        }
    </style>
</head>
<body>

    <div class="progress-indicator" id="progress"></div>

    <div class="deck-container" id="deck">
        
        <!-- COVER -->
        <div class="slide cover active">
            <p style="color: var(--accent); letter-spacing: 4px; font-weight: 600; margin-bottom: 20px;">STRATEGIC SESSION 2026</p>
            <h1>战略复盘与规划</h1>
            <h2>2026年度品牌头脑风暴</h2>
            <div class="meta-info">
                <p>作者：谢越</p>
                <p>版本：1.1</p>
                <p>日期：2026/01/26</p>
            </div>
            <!-- 隐形下载按钮 -->
            <button class="download-btn" onclick="downloadHTML()">Download File</button>
        </div>

        <!-- 01 REVIEW - 2023 -->
        <div class="slide">
            <h1>一、复盘过去3年，我们做对了什么</h1>
            <h3>📅 2023年：摸索与转型</h3>
            <div class="timeline-container">
                <div class="timeline-item">
                    <div class="stage-label">时间：2023.3–2023.12</div>
                    <div class="grid-2">
                        <div>
                            <p style="font-weight:700; margin-bottom:10px;">所处阶段</p>
                            <ul>
                                <li>疫情结束</li>
                                <li>开始尝试转型到active wear精品</li>
                                <li>学习摸索社媒</li>
                                
                            </ul>
                        </div>
                        <div>
                            <p style="font-weight:700; margin-bottom:10px;">关键动作与成果</p>
                            <ul>
                                <li>万小燕入职（5月）</li>
                                <li>关楚彤入职（10月）</li>
                                <li class="highlight-bold">黑五美背jumpsuit成TikTok爆款</li>
                                <li>尝试有缝/瑜伽/网球裙/T恤</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- 01 REVIEW - 2024 -->
        <div class="slide">
            <h1>一、复盘过去3年，做对了什么</h1>
            <h3>📅 2024年：聚焦与成型</h3>
            <div class="timeline-container">
                <div class="timeline-item">
                    <div class="stage-label">时间：2024.1–2024.12</div>
                    <div class="grid-2">
                        <div>
                            <p style="font-weight:700; margin-bottom:10px;">所处阶段</p>
                            <ul>
                                <li>品类：完全确定专注在无痕文胸方向</li>
                                <li>社媒团队成型，组建起了5个小组团队</li>
                                
                            </ul>
                        </div>
                        <div>
                            <p style="font-weight:700; margin-bottom:10px;">关键动作与成果</p>
                            <ul>
                                <li>万小燕离职（7月）</li>
                                <li>关楚彤离职（12月）</li>
                                <li>果冻和波浪成功成为爆款。</li>
                                <li>Vertvie & OEAK在Amazon盈利（11-12月）</li>
                                <li>社媒团队组建：四部（2组）、五部（3组）</li>
                                <li>品类外部人员的引进</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- 01 REVIEW - 2025 -->
        <div class="slide">
            <h1>一、复盘过去3年，做对了什么</h1>
            <h3>📅 2025年：爆发与深化</h3>
            <div class="timeline-container">
                <div class="timeline-item">
                    <div class="stage-label">时间：2025.1–2025.12</div>
                    <div class="grid-2">
                        <div>
                            <p style="font-weight:700; margin-bottom:10px;">所处阶段</p>
                            <ul>
                                <li>深化社媒推广</li>
                                <li>精准开款（宝石领成功）</li>
                            </ul>
                        </div>
                        <div>
                            <p style="font-weight:700; margin-bottom:10px;">关键动作与成果</p>
                            <ul>
                                <li>OEAK TikTok月销百万美金（3-4月）</li>
                                <li>Amazon会员日达峰值（7月）</li>
                                <li>Letsjoli开始盈利，上百万美金（6-8月）</li>
                                <li class="highlight-bold">OEAK深V成Amazon服装类第一（9月）</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- 01 REVIEW - SUMMARY -->
        <div class="slide">
            <h1>一、复盘过去3年，做对了什么</h1>
            <h3>✅ 关键成功点总结</h3>
            <div class="content-card">
                <ol>
                    <li><strong>找到了正确类目。</strong>聚焦Everyday bra，主攻无痕文胸。这个类目竞争对手较弱，无痕文胸处于上升趋势，自带流量。</li>
                    <li><strong>社媒能力。</strong>通过引进外部优秀公司的社媒人员进入公司，在学习摸索过程中，逐步形成了一套自己的打法。</li>
                    <li><strong>聚焦。</strong>学会了聚焦，舍弃了那些我们没有机会、竞争对手很强的类目。</li>
                </ol>
            </div>
        </div>

        <!-- 02 TRAFFIC - DEF -->
        <div class="slide">
            <h1>二、流量型公司</h1>
            <div class="content-card">
                <p><strong>流量型公司：</strong>靠精准发现爆款、找到自带流量的类目，在获取流量上，无论是站外，还是站内，都有自己独特的获取流量的方法。</p>
                <p style="margin-top:10px; color:#666;">铺货公司、精铺公司、在不同的类目间打一枪换一炮公司，都属于流量型公司。</p>
            </div>
            
            <h3 style="margin-top: 30px;">过去两年，本质上我们还是一家流量型公司</h3>
            <ul>
                <li>无痕文胸在Everyday bra类目中自带流量，竞争对手不强，而且体量够大。（产品自带流量）</li>
                <li>主要通过社媒流量带动站内流量。（站外）</li>
                <li>TikTok闭环流量及外溢流量。（Tiktok）</li>
                <li>站内广告流量，在产品推广初期，推动listing进入前100名，为社媒进入打下基础。（站内广告）</li>
            </ul>
        </div>

        <!-- 02 TRAFFIC - GROWTH -->
        <div class="slide">
            <h1>二、流量型公司：如何增长</h1>
            <p>作为一家流量型公司，在众多强劲竞争对手涌入的情况下，如何继续增长或者说守住基本盘？我们作为流量型公司，在当前市场竞争的压力下，需要解决以下一些关键点，可能才能够继续增长或者不退步。</p>
            
            <div class="content-card">
                <ul>
                    <li><strong>跟款能力：</strong>要有持续不断，找到自带流量的爆款产品的能力。</li>
                    <li><strong>自研能力：</strong>自我创新/研发的产品，精准度要很高，减少盲目开发带来的浪费。</li>
                    <li><strong>发现蓝海能力：</strong>能够不断发现下一个类似无痕文胸Everyday一样的类目，打不过就换一个赛道，找到另外一个自带流量、竞对不强、适合社媒推广的品类。</li>
                    <li><strong>扩充社媒流量来源：</strong>扩充方向，不依赖于单一的Ins平台
                        <ul>
                            <li>Facebook上的Reel、Post和Story</li>
                            <li>Ins走通广告模式，用广告来推爆Ins视频。</li>
                            <li>在YouTube上找到有价值的网红，在长视频上进行发力。</li>
                            <li>真正掌握Tiktok的打法，能够做到底子不差的产品，我们都能够推爆到头部，TikTok shop闭环收割流量，Amazon收获外溢流量。</li>
                        </ul>
                    </li>
                    <li><strong>其他流量获取能力：</strong>类似shecurve，不走正道，盗用红人视频引流到独立站。</li>
                </ul>
            </div>
        </div>

        <!-- 02 TRAFFIC - CHALLENGES -->
        <div class="slide">
            <h1>二、流量型公司：困难与挑战</h1>
            <p>我们成为流量型公司，目前遇到的困难，以及会面临的挑战：</p>
            <div class="grid-2">
                <div>
                    <ul>
                        <li>Tiktok shop上的打法，还没有完全吃透。</li>
                        <li>社媒BD团队的复制和扩充还未成功。</li>
                        <li>社媒上的赛道越来越拥挤，公司内部多个团队竞争红人资源。</li>
                        <li>运营广告能力很难有质的突破。</li>
                    </ul>
                </div>
                <div>
                    <ul>
                        <li>目前已有产品的优化速度和效果，并不尽人意。品类人员负责的产品太多，并不专注。品类的很多问题，最终要解决，还是需要高层去盯和突破，但高层精力有限。</li>
                        <li>能跟款的爆款越来越少，目前都是其他人跟我们的爆款。</li>
                        <li>跟款HSIA和Inlyric的爆款，推成功的难度非常大。</li>
                        <li>品牌产品布局杂乱。</li>
                    </ul>
                </div>
            </div>
            <div style="margin-top: 30px; text-align: center; font-weight: 700; color: var(--accent);">
                成为一家强大的流量型的公司，我们面临很多挑战，同时护城河也无法建立。
            </div>
        </div>

        <!-- 03 PRODUCT COMPANY - DEF -->
        <div class="slide">
            <h1>三、产品为导向的品牌公司</h1>
            <p>还有一类公司，专心耕耘于某一个行业，某一个品类，几十年都做同一个行业，在这个类目中，不断优化升级产品。我们先称之为产品公司，先不称之为产品品牌公司。</p>
            
            <div class="grid-2">
                <div class="content-card">
                    <p><strong>产品公司和流量型公司的区别：</strong></p>
                    <p style="margin-top:10px;"><strong>产品公司的老板：</strong>经常去聊天沟通的，都是上下游的伙伴、工厂合作伙伴、行业内的人士，一天到晚想的是产品如何升级。</p>
                    <p style="margin-top:10px;"><strong>流量型公司的老板：</strong>经常参加的是各类电商论坛、电商会议，研究的是各种流量来源的打法。</p>
                </div>
                <div>
                    <p>我们熟悉的HSIA和CRZ Yoga都是产品类型的公司。最近我去参加拉斯维加斯的CES（全球消费电子），我们附近的宁波市有不少认识的Amazon商家，都去参加了这个展会，在这个展会上将最新的产品推向市场。一家中国厂商参加CES展会（4天左右的展览），花费的费用基本在500万人民币以上。这些厂商，也是产品型公司，几十年就专研某一类产品。</p>
                </div>
            </div>
        </div>

        <!-- 03 PRODUCT COMPANY - PERSONA -->
        <div class="slide">
            <h1>三、产品公司：画像与动作</h1>
            <div class="grid-2">
                <div>
                    <h3>核心画像</h3>
                    <ul>
                        <li>深耕产品，只做一个行业。</li>
                        <li>研发部门专业且强大。</li>
                        <li>重视客户、市场的每一个反馈，以解决客户的每一个痛点为己任，不断升级推出符合市场需求的产品。</li>
                        <li>以产品赢得消费者的心，让产品自带流量。</li>
                        <li>公司对外的宣传，不是去讲情怀，而是讲自己的产品有多优秀。</li>
                    </ul>
                </div>
                <div>
                    <h3>核心动作</h3>
                    <ul>
                        <li>专利布局</li>
                        <li>产品面料不断研发</li>
                        <li>参加业界展会</li>
                        <li>产品宣传（而非品牌宣传）</li>
                        <li>产品是绝对核心，辅以市场宣传+流量引入</li>
                    </ul>
                </div>
            </div>
            
            <h3 style="margin-top: 30px;">产品公司的发展路径</h3>
            <p>产品公司，显然不是一两年就可以做成功的，需要静得下心，抵制得住挣快钱的诱惑，在研发上投入大量的时间和资源，经过多年的不断优化和调整，形成自己的研发体系，不断推出升级过的产品。</p>
            <p>产品公司，坚持以产品为核心，不断深耕，以产品质量在市场竞争中取胜，久而久之，随着在消费者口碑的传播，一家产品公司就变成了一家品牌公司。</p>
        </div>

        <!-- 04 EMOTIONAL -->
        <div class="slide">
            <h1>四、情感为导向的品牌公司</h1>
            <p>还有一类公司，产品很普通，卖产品主要靠讲故事，给客户提供情绪价值。</p>
            <p>由于我们面对的是海外市场/美国市场，我们行业内的这类公司，通常在美国。我们中国人是很难跟美国人讲故事的，讲情感的，哪怕你移民了美国也很难，因为你其实不理解美国的文化。</p>
            
            <div class="content-card">
                <p><strong>特征描述：</strong></p>
                <ul>
                    <li>注重品牌故事，产品普通，消费者为情怀买单。宣传的内容，通常跟人生、生活态度、价值观挂钩。</li>
                    <li>鼓吹宣扬的是一种生活态度，价值观。例如：穿了我的文胸，你就无所畏惧了。</li>
                    <li>产品的价格，通常很高，走高利润模式。</li>
                    <li>通常还会找一些契合自己品牌风格的明星代言。</li>
                </ul>
            </div>
            <p style="font-size: 0.9rem; color: #666;">例子：可口可乐（普通糖水卖出生活态度）、Victoria's Secret（性感Fashion属性，但社会环境变化后，难以挽回不断下滑的趋势）。Skims、HoneyLove、ThirdLove、shapermint这些美国本土公司，虽然在产品上也解决了消费者的一部分痛点，但更多还是在向消费者售卖情绪价值。我们所知道的各种奢侈品牌公司，是绝对的情绪价值提供者，产品其实是很一般的。Nike Adidas这些超大型的品牌公司，不在我们关注之列。</p>
        </div>

        <!-- 04 EMOTIONAL - CHALLENGE -->
        <div class="slide">
            <h1>四、情感导向的挑战</h1>
            <h3>深耕产品，依靠产品取胜</h3>
            <p>回归到我们内衣行业，尤其是文胸行业，做一家情感为导向的品牌公司，对于我们来说，其实是很难：</p>
            <ol>
                <li>这类虚无缥缈，不接地气的情感/精神宣传，我们一家中国基因的公司，很难做到。</li>
                <li>社会环境发生变化，你宣传的精神不再被接受了，下滑的颓势将难以挽回。</li>
                <li>文胸偏功能性，客户更关注功能，而不是情绪价值。</li>
                <li>以产品为核心，解决客户痛点，我们发展得更久远一点。</li>
            </ol>
            
            <div class="content-card" style="border-left: 5px solid var(--accent);">
                <p style="font-weight: 700;">结论：我们做不成一家提供情绪价值的品牌公司，我们更可能的路径是，依靠产品取胜，深耕产品，成为一家产品公司，也许因为我们的产品还做得不错，最终我们也能够成为被美国消费者认可的一家品牌公司。</p>
            </div>
        </div>

        <!-- 05 US vs CN -->
        <div class="slide">
            <h1>五、美国本土公司和中国公司各自的优势</h1>
            <p>我们文胸这个行业，存在不少美国本土在线品牌，但有更多的中国竞争对手、同行公司。其实中国公司和美国公司，在文胸的在线业务运营上，是各有优势和劣势的。</p>
            
            <div class="vs-grid">
                <div>
                    <h2 style="font-size: 1.2rem;">本土品牌</h2>
                    <p style="font-size: 0.8rem; color: #999; margin-bottom: 20px;">(如Honeylove, eby, ThirdLove, Skims)</p>
                    <ul>
                        <li>理解客户，产品开发/研发更契合本土市场</li>
                        <li>尺码把控比较精准</li>
                        <li>擅长营销、讲故事</li>
                        <li>在本土市场，比较容易和当地机构组织、大红人合作</li>
                        <li>进入线下市场较为容易</li>
                        <li>擅长制作内容</li>
                        <li>擅长与客户互动</li>
                    </ul>
                </div>
                <div class="vs-divider"></div>
                <div>
                    <h2 style="font-size: 1.2rem;">中国公司</h2>
                    <p style="font-size: 0.8rem; color: #999; margin-bottom: 20px;">(如我们、千洛crz yoga等)</p>
                    <ul>
                        <li>强在运营及广告能力（线上广告能力）</li>
                        <li>供应链效率高</li>
                        <li>产品优化的速度</li>
                        <li>批量网红合作的能力和效率</li>
                        <li>运营成本低</li>
                    </ul>
                </div>
            </div>
            
            <div class="grid-2" style="margin-top: 20px; border-top: 1px solid #eee; padding-top: 20px;">
                <p style="font-weight:700;">总结：美国品牌擅长讲故事、搞品宣</p>
                <p style="font-weight:700;">总结：中国公司勤奋、吃苦、逻辑性强，擅长数据分析、改进产品。</p>
            </div>
        </div>

        <!-- 05 US vs CN - GOAL -->
        <div class="slide">
            <h1>五、核心优势与目标</h1>
            <p>我们作为一家中国公司，在产品的优化升级上，有能力做到快速和精准，这个优势是碾压美国本土品牌的。HoneyLove这些品牌公司，虽然有能力去研发新品，但是在新品改善和优化这方面，他们是很弱的，因为这需要大量的人力投入，而美国公司的人力成本非常高，人力成本恰恰是中国公司的优势。</p>
            
            <div class="content-card">
                <p style="font-size: 1.2rem; font-weight: 700;">所以，在未来，我们的产品，在Amazon上的review，一定是要高于美国本土品牌，也要高于中国竞争对手（因为我们是一家专业产品公司，大部分中国竞争对手是流量型公司）。</p>
                <p style="margin-top: 15px; color: var(--accent); font-weight: 700;">如果没有做到这点，我们的产品研发部门就是不合格的。</p>
            </div>
        </div>

        <!-- 06 GOAL - MODEL -->
        <div class="slide">
            <h1>六、我们目标是先成为一家产品公司，再成为一家品牌公司</h1>
            <h3>核心商业模型</h3>
            <p>我们目标是先成为一家产品公司，我们的核心要素有三点：产品、流量、品牌宣传，这三个要素形成一个三角形，这是我们的核心商业模型。</p>
            <ol>
                <li>产品是我们的核心、基础。</li>
                <li>辅以强大的流量获取能力。</li>
                <li>品牌宣传进行进一步赋能。</li>
            </ol>
            
            <div class="grid-2">
                <div class="content-card">
                    <p><strong>中国公司优势：</strong>作为一家中国公司，在供应链、运营效率和成本上的优势，可以帮助我们：</p>
                    <ul>
                        <li>在产品研发、优化和迭代上，具备比美国公司更强的能力，更快的速度。</li>
                        <li>在流量获取上，相比美国本土公司，我们的效率更高，成本更低。</li>
                    </ul>
                </div>
                <div class="content-card">
                    <p><strong>美国团队优势：</strong>未来成立的美国本土团队，则可以：</p>
                    <ul>
                        <li>帮助我们在产品研发上研发出更加本地化的产品，更加契合消费者的需求。</li>
                        <li>在品牌宣传上，让我们更加本地化，更容易获得消费者的认可。</li>
                        <li>在直接流量获取上、内容创作上，也能够提供帮助。</li>
                    </ul>
                </div>
            </div>
            <p style="font-size: 0.9rem; margin-top: 10px; color: #666;">在美国成立本土团队，虽然面临着成本很高、流程复杂、沟通效率低的问题，但它可以帮助我们拉开和中国竞争对手的差距，形成一定宽度的护城河。</p>
        </div>

        <!-- 06 GOAL - VISION -->
        <div class="slide">
            <h1>六、目标愿景</h1>
            <p>所以，让我们成为一家产品为导向的品牌公司，让我们：</p>
            <ol>
                <li>依靠产品取胜，辅以中国供应链及运营优势，加以美国本土化对产品研发、流量获取以及产品宣传的支持。</li>
                <li>我们不讲故事，不讲情感，只讲产品，让消费者记住我们的产品而不是故事。</li>
            </ol>
            
            <div class="content-card">
                <p><strong>我们期待消费者，对我们的印象是：</strong></p>
                <ul>
                    <li>专业的文胸品牌公司。</li>
                    <li>产品质量优秀，针对不同的人群解决了很多痛点。</li>
                    <li>尺码体系很精准，买来的文胸很合身。</li>
                    <li>性价比超高的，质量比美国品牌优秀，价格只是他们一半。</li>
                    <li>会不断推出升级产品的，而且升级产品的速度很快，一代比一代优秀。</li>
                    <li>可以信赖一辈子的文胸品牌。</li>
                </ul>
            </div>
            <h2 style="text-align: center; margin-top: 30px; letter-spacing: 2px;">“一辈子买文胸，选我们，就对了”</h2>
        </div>

        <!-- 07 LAYOUT - PROFESSIONAL -->
        <div class="slide">
            <h1>七、产品布局：专业与性价比</h1>
            <h3>产品品牌要专业</h3>
            <p>要成为一家产品为导向的品牌公司，首先我们的品牌必须专业、聚焦。文胸类目，即使是Everyday Bra类目，也还有很多细分的产品线，每一个产品线还是有很大的不同。如果一个品牌什么都卖，那它不是一个品牌，而是一个卖场。而对于卖场，消费者是没有什么粘性和忠诚度的，消费者很难形成对该品牌的认知和记忆。</p>
            <p style="font-size: 0.9rem; color: #666;">案例：Hanes（Bali）针对不同的客户群体，形成了一个文胸的品牌矩阵。CRZ Yoga（Essenther）也是针对不同的产品线，多品牌布局，愿景是覆盖女人生命中的每一个阶段。他们针对不同的客户群体、不同的人生阶段，形成了一个很大的品牌矩阵，但每一个品牌都很聚焦。</p>
            
            <h3 style="margin-top: 30px;">做高性价比的产品，不做高端产品</h3>
            <p>放低姿态，我们中国公司的基因特性，以及团队配置能力，我们是无法做高端品牌产品的。我们要做中低端，走性价比路线，依靠产品质量好、价格好来赢得市场。</p>
            <ul>
                <li>买我们产品的人群，本身也不是高端人群，他们是中低收入人群，是注重性价比的。</li>
                <li>哪一天Lululemon、Alo这些品牌推出无痕文胸，高端消费者都会去这些品牌购买。</li>
                <li>主动购买我们产品的那部分消费者，一定不是因为我们产品的情感属性来购买，而是因为我们的产品质量属性、价格属性、库存充足，才来购买。</li>
                <li>被动购买的消费者，则是被我们流量大量击中，瞬间被转化，他们产生购买行为也是因为：我们的产品评价好，价格好，品牌专业。</li>
            </ul>
        </div>

        <!-- 07 LAYOUT - PRINCIPLE -->
        <div class="slide">
            <h1>七、产品布局：核心原则</h1>
            <h3>产品线布局（核心：专业）</h3>
            <div class="content-card">
                <p>我们产品线布局有一个原则：做一个产品线，必须全力以赴；或者成功，成为头部品牌（行业前三）；或者失败，止损退出。我们忌讳：浅尝则止，未尽全力，轻易言败。</p>
            </div>
            
            <p>每一个类目，每一个产品线，竞争都是激烈的，今天不激烈，明天也会激烈。无痕文胸就是一个案例，随着我们在这个类目的成功，越来越多的优秀竞争者进入，激烈的竞争是不可避免的，但这就是人生常态。我们不能“打一枪换一炮，打不过就跑”，无痕文胸不行了，我们就换个其他类目去做。人这一辈子，总是要有点骨气的。</p>
            <p>文胸子线很多，我们不可能覆盖所有的产品线。再聪明的人精力都有限，也不是无所不能，什么都能成功。公司也一样，也不是针对每一个业务，喊喊口号、定定目标就能成功的。</p>
            <p>衡量目前公司的实际实力状况，我们要承认我们公司还不是很强，我们要设定脚踏实地的目标和方向，勿好高骛远，定一大堆不可能实现的目标。</p>
        </div>

        <!-- 07 LAYOUT - FOCUS AREAS -->
        <div class="slide">
            <h1>七、产品布局：重点投入方向</h1>
            <p>我们重点投入的产品线：</p>
            
            <div class="content-card">
                <p style="font-weight:700;">1. 无痕+周边的强关联产品（透肤袜、轻塑裤、内裤）</p>
                <ul>
                    <li>舒适+支撑之间平衡</li>
                    <li>面料创新</li>
                    <li>尺码统一及优化（持续）</li>
                    <li>解决痛点</li>
                    <li>创新设计（可以抄国内）</li>
                </ul>
            </div>
            
            <div class="grid-2">
                <div class="content-card">
                    <p style="font-weight:700;">2. 大码解决方案（不分工艺，为大胸人群提供全方面的解决方案）</p>
                    <ul>
                        <li>HSIA的大胸显小系列</li>
                        <li>无痕大码的解决方案</li>
                        <li>无钢圈大码</li>
                        <li>涵盖CRZ 的delimira品牌</li>
                    </ul>
                </div>
                <div class="content-card">
                    <p style="font-weight:700;">3. 简约式时尚：（minimalist，针对年轻时尚群体）</p>
                    <ul>
                        <li>时尚、舒适、美丽、Skims平替，但不是过于性感和美丽</li>
                        <li>涵盖CRZ 的Inlyric</li>
                        <li>CRZ Dobreva 品牌也纳入进来。</li>
                    </ul>
                </div>
            </div>
        </div>

        <!-- 07 LAYOUT - STRATEGY -->
        <div class="slide">
            <h1>七、产品布局：战略聚焦</h1>
            <p><strong>无痕文胸</strong>还是我们的基本盘，是我们的主“线”，我们必须深耕这个系列，把产品研究透，通过优秀的产品来抵御流量型竞争对手的进攻。</p>
            
            <p><strong>大码解决方案</strong>，会是我们一个未来增长点，但鉴于供应链、产品研发方面还需要大量的投入，今年对于竞对HSIA的大胸显小系列，我们还是处于跟随状态。</p>
            
            <p><strong>简约式时尚</strong>，也是我们去努力探索的一条线，它具备一定的社媒属性，是处于我们的舒适区的，但在工艺、产品端还是会有很多挑战。2026年也是处于跟随和探索状态，找到个别可以突破的“点”。</p>
            
            <div class="content-card" style="margin-top: 30px; text-align: center; font-weight: 700;">
                团队、组织的资源和能力是有限的，我们无法覆盖所有的产品线，让我们先聚焦以上三个主要产品线，将产品、流量和品宣都先做到极致。
            </div>
        </div>

        <!-- 08 CHANNELS -->
        <div class="slide">
            <h1>八、品牌布局/销售渠道布局</h1>
            <h3>渠道布局</h3>
            <ul>
                <li><strong>主要战场：</strong>Amazon（重点）</li>
                <li><strong>战略渠道：</strong>Tiktok（战略重点）</li>
                <li><strong>流量渠道：</strong>Walmart（获取现金流）</li>
                <li><strong>探索：</strong>独立站</li>
            </ul>
            <p>2026年，我们的聚焦核心还是产品，在销售渠道方面，不做过多的探索和扩充，不应分散精力；因此，销售渠道方面，依旧聚焦Amazon和Tiktok Shop，同时在独立站和Walmart的销售方面进行一定的探索。</p>
            
            <h3 style="margin-top: 30px;">产品线双品牌布局</h3>
            <p>每一条产品线，我们都将布局两个品牌，而不是一个品牌。在公司发展的这个阶段，Amazon和Tiktok依旧是我们的主力战场，在这两个渠道上，单品牌布局，存在着巨大的风险。</p>
        </div>

        <!-- 08 DUAL BRAND - PROS CONS -->
        <div class="slide">
            <h1>八、品牌布局：双品牌策略</h1>
            <div class="grid-2">
                <div class="content-card" style="border-left: 4px solid #999;">
                    <p style="font-weight:700; color:#666; margin-bottom:10px;">单品牌布局的弊端：</p>
                    <ul>
                        <li>看中的产品线，具备很大的潜力，但假如团队不给力，切换团队成本高，时间巨大浪费，风险巨大。</li>
                        <li>Amazon和Tiktok这些渠道，头部链接坑位多，我们单品牌很难占据到尽可能多的坑位，坑位很容易被其他竞争对手抢占。</li>
                        <li>无论是Amazon，还是Tiktok，单品牌运作存在巨大的不可抗拒的账号、品牌风险。</li>
                        <li>单品牌运作，库存风险高。</li>
                    </ul>
                </div>
                <div class="content-card" style="border-left: 4px solid var(--accent);">
                    <p style="font-weight:700; color:var(--accent); margin-bottom:10px;">双品牌布局的优势：</p>
                    <ul>
                        <li>不同团队，可能运作思路差不多，但执行能力不一样，能够提升我们成功的概率。</li>
                        <li>一个品牌出现问题，品牌、账号、团队都可能出现问题，不会影响另外一个品牌。</li>
                        <li>双团队，双品牌不会存在目前四个品牌过度竞争的情况。</li>
                        <li>双团队，双品牌可以横向进行数据对比，便于我们准确地理解业务的实际状况。</li>
                        <li>两个品牌可尝试不同方向产品，形成各自鲜明特色；例如：OEAK就是深V的代名词，而Vertvie则是？的代名词。</li>
                        <li>Amazon和Tiktok的流量分配机制，不管是平台算法，还是站外网红自然流量的进入，都有一定的运气成分，多一个品牌，增加被运气砸中的概率。</li>
                        <li>库存风险降低。</li>
                        <li>两个品牌间良性的竞争，能够互相促进进步。</li>
                    </ul>
                </div>
            </div>
        </div>

        <!-- 08 BRAND MATRIX -->
        <div class="slide">
            <h1>八、品牌布局：三条产品线需要八个品牌</h1>
            <div class="brand-grid">
                <div class="brand-item">
                    <span class="brand-tag">无痕文胸+舒适周边</span>
                    <p><strong>OEAK</strong></p>
                    <p><strong>VertVie</strong></p>
                </div>
                <div class="brand-item">
                    <span class="brand-tag">大胸解决方案</span>
                    <p><strong>Letsjoli</strong></p>
                    <p><strong>Procloud</strong></p>
                </div>
                <div class="brand-item">
                    <span class="brand-tag">简约时尚</span>
                    <p>新品牌5</p>
                    <p>新品牌6</p>
                </div>
                <div class="brand-item">
                    <span class="brand-tag">极致性价比</span>
                    <p>新品牌7</p>
                    <p>（新品牌8）</p>
                </div>
            </div>
            <p style="margin-top: 20px; font-size: 0.9rem; color: #666;">*我们除掉三条产品线布局6个品牌外，可能还会布局另外2个品牌，以低价+组合的方式，阻击创荣的两个品牌。<br>*ProKloud和LetsJoli都定位大胸解决方案</p>
        </div>

        <!-- 08 OEAK POSITION -->
        <div class="slide">
            <h1>八、OEAK品牌的定位</h1>
            <p>虽然OEAK目前是Everyday的市场份额最大的品牌，但我们要清醒地明白，这个结果，并不是因为OEAK品牌力有多强，产品有多好，而是在过往2年的运作过程中，Amazon上 Everyday bra生态不断变化发展，最终导致流量选择了它，成为市场份额最高的一个Amazon品牌。它是一个结果，但并不是最初的目标。</p>
            
            <div class="content-card">
                <p><strong>成因：</strong>不同运营团队、不同社媒团队、平台机遇、Tiktok Shop流量OEAK店铺的外溢、上新产品、推广节奏的不同、其他偶然因素。</p>
                <p style="margin-top:10px;">各种因素，导致最后OEAK成为Amazon市场份额最高的品牌，它是一个生态最终选择的结果。</p>
                <p style="margin-top:10px; font-weight:700;">流量会选择OEAK，生态会选择OEAK，在运作的过程中，它们也可能抛弃OEAK。</p>
            </div>
            
            <p>这也是为什么我们不会定位OEAK为我们一个唯一的超级大品牌，它只是我们品牌矩阵中的一员，只是目前市场份额占有率最高而已。最终它能否真正在位巨无霸品牌，还要看团队的努力，运气的眷顾，最终消费者是否认可接受它。</p>
            <p style="margin-top:15px; font-weight:700; color:var(--accent);">所以，OEAK不会成为我们的唯一超级主品牌，而是品牌矩阵中众多品牌的一员；它可能最优秀，也可能被其他品牌赶超。</p>
        </div>

        <!-- 09 FUTURE VISION -->
        <div class="slide">
            <h1>九、未来愿景</h1>
            <p>期许通过5-10年的努力，我们旗下的众多品牌因为产品质量的绝对优秀，被消费者认可，形成了很强的品牌认知度；成为 Everyday bra线上市场的绝对主导者、领先者。</p>
            
            <table>
                <thead>
                    <tr><th>市场</th><th>当前规模</th><th>目标规模</th></tr>
                </thead>
                <tbody>
                    <tr><td>Amazon US</td><td>13%市占率</td><td><strong>18–20%</strong></td></tr>
                    <tr><td>TikTok US</td><td>15%市占率</td><td><strong>20–25%</strong></td></tr>
                    <tr><td>独立站</td><td>2K/月</td><td>百万级别</td></tr>
                    <tr><td>其他线上渠道（Walmart等）</td><td>–</td><td>逐步渗透</td></tr>
                    <tr><td>线下商超</td><td>–</td><td>逐步进入</td></tr>
                </tbody>
            </table>
            
            <p style="margin-top: 30px;">我们的模板：CRZ Yoga, Bali (Hanes)</p>
            <h2 style="text-align: center; margin-top: 30px; color: var(--accent);">期许能够早日突破20亿人民币的销售额。</h2>
        </div>

        <!-- 10 TRANSITION -->
        <div class="slide">
            <h1>十、2026年——战略转型期</h1>
            <h3>流量和产品并行</h3>
            <p>2026年，是我们从流量型公司向产品型公司转型的关键一年，我们目标是成为一家产品型公司、品牌型公司，但伟大的目标往往不是能够一蹴而就的，它需要巨大的时间和资金的投入。</p>
            <p>为了保证公司的现金流和增强公司的资金能力，在转型期间，我们也会去运作一些有潜力的、不在我们主要产品线覆盖范围的、自带流量的爆款产品，从这些单独的“点”获取的收益，反哺到我们的产品建设和品牌建设的伟大征程中去。</p>
            
            <div class="grid-2">
                <div class="content-card">
                    <p><strong>这些单独的“点”，必须满足以下条件：</strong></p>
                    <ul>
                        <li>产品本身自带流量。</li>
                        <li>在我们的舒适区，社媒打法生效。</li>
                        <li>对流量型竞争对手可以进行一定的进攻。</li>
                        <li>不占用产品部门、供应链部门、流量部门过多的资源。</li>
                        <li>高利润、高周转。</li>
                        <li>库存容易控制，不容易积压。</li>
                        <li>和文胸类目依旧强关联，未来我们有机会以“线”的方式进入。</li>
                        <li>不会有损我们品牌形象。</li>
                    </ul>
                </div>
                <div class="content-card">
                    <p><strong>这些“点”可能是：</strong></p>
                    <ul>
                        <li>粘贴文胸？</li>
                        <li>...</li>
                    </ul>
                </div>
            </div>
        </div>

        <!-- 10 TRANSITION - BRAND PROMO -->
        <div class="slide">
            <h1>十、2026年：品宣不会重点投入</h1>
            <p>我们的品宣是基于产品进行宣传，在我们“产品”这个基础还没有夯实时，我们并不会投入大量的资源去进行品宣。</p>
            <p>但我们会：</p>
            
            <div class="content-card">
                <ul>
                    <li>产品的包装更加专业化，形成品牌印记。</li>
                    <li>图片、视觉、模特的对外视觉传递统一化、品牌化，在客户心中形成独特的记忆点。</li>
                    <li>针对真正解决了客户痛点的产品，投入适当的资源，进行品牌宣传。</li>
                </ul>
            </div>
        </div>

        <!-- 11 SUMMARY -->
        <div class="slide">
            <h1>十一、2026战略总结</h1>
            
            <!-- Removed grid-2, content is now sequential -->
            
            <h3 style="margin-top:0;">流量型向产品型、品牌型公司转变</h3>
            <p>我们目标是从一家流量型公司向产品公司转型，最终成为一家品牌公司。通过布局品牌矩阵，满足不同消费者对日常文胸的不同需求，最终成为一家专业的内衣文胸品牌公司。</p>
            
            <h3>聚焦三个产品线</h3>
            <ul>
                <li>聚焦无痕文胸、大码文胸解决方案、简约型时尚文胸；</li>
                <li>无痕文胸是基本盘，是战略重点。</li>
                <li>大码和简约时尚系列，今年进行初步探索，力争打造成功几款产品。</li>
            </ul>

             <h3 style="margin-top:0;">单产品线，双品牌布局</h3>
            <ul>
                <li>OEAK和VertVie主攻无痕系列，但需要形成自己鲜明的特色。OEAK成为深V的代名词，而VertVie在消费者的心智中，则是？</li>
                <li>ProKloud和LetsJoli主攻大码解决方案</li>
                <li>品牌5 品牌6，主攻简约时尚型文胸。</li>
                <li>品牌7 品牌8，主攻组合和极致性价比。</li>
            </ul>
            
            
            <h3>渠道布局</h3>
            <ul>
                <li>主攻Amazon渠道，保持领先地位。</li>
                <li>Tiktok渠道进行战略突破，形成成熟打法。</li>
                <li>独立站进行初步探索。</li>
                <li>Walmart补充现金流。</li>
            </ul>
            
            <div class="content-card" style="margin-top: 20px;">
                <p><strong>2026年为转型期-流量和产品并行、品宣微行</strong></p>
                <p>在向产品转型的同时，加强和提升流量的获取能力。也适当运作一些爆款非主线产品，为转型提供资金上的支持。但这些产品必须符合一定的条件。在“产品”基础夯实前，品宣上并不会投入大量的资源。</p>
            </div>
        </div>

        <!-- 12 KEY TASKS - PART 1 -->
        <div class="slide">
            <h1>十二、2026年重点突破任务 (1)</h1>
            
            <h3 style="margin-top:0;">业务架构</h3>
            <ul>
                <li>产品线调整完成</li>
                <li>六个（八个）专业品牌布局完成。</li>
            </ul>
            
            <h3>产品</h3>
            <ul>
                <li>请新英补充</li>
            </ul>
            
            <h3>流量获取</h3>
            <ul>
                <li>TikTok Shop打法成型，真正掌握Tiktok的打法。</li>
                <li>布局ProKloud和LetsJoli品牌进入TK。</li>
                <li>扩充其他非Ins的社媒流量来源，为Amazon引流。</li>
                <li>突破facebook放量的瓶颈</li>
                <li>能够有效复制和裂变社媒BD团队</li>
                <li>Inlyric系列产品，取得“点”的突破。</li>
                <li>HSIA系列产品，取得“点”的突破。</li>
                <li>Walmart市场的进入</li>
            </ul>
        </div>

        <!-- 12 KEY TASKS - PART 2 -->
        <div class="slide">
            <h1>十二、2026年重点突破任务 (2)</h1>
            
            <h3 style="margin-top:0;">品牌宣传</h3>
            <ul>
                <li>优秀的品宣团队的建立</li>
                <li>品宣建立OEAK和深V的强关联，在消费者形成心智记忆。</li>
                <li>重新设计不同品牌产品的包装，通过视觉和内容设计，形成品牌独特记忆点</li>
            </ul>
            
            <h3>综合项目</h3>
            <ul>
                <li>OEAK的深V大爆款打造成巨无霸</li>
                <li>透肤袜全年大项目</li>
                <li>抹胸全年大项目</li>
            </ul>
            
            <h3>本地化团队的建立</h3>
            <ul>
                <li>美国本地化团队的建立</li>
                <li>线下网红资源沟通建联</li>
                <li>直播的尝试</li>
                <li>产品研发的支持</li>
                <li>产品呈现视觉文字内容、包装等的支持</li>
                <li>渗透到当地的展会</li>
                <li>实体店的开设——和客户建立好链接</li>
            </ul>
            
            <h3>组织和团队建设</h3>
            <ul>
                <li>不断升级现有团队实力，使各个团队更强。</li>
                <li>实现对各个团队进行更精准的考核与评估。</li>
            </ul>
        </div>

        <!-- 13 ACTION PLAN -->
        <div class="slide">
            <h1>十三、2026年行动时间计划</h1>
            <p style="margin-top: 50px; text-align: center; font-size: 1.5rem; color: #999;">形成一张时间计划表</p>
        </div>

    </div>

    <!-- 导航 -->
    <div class="nav-footer">
        <div class="slide-count" id="slideCount">1 / 32</div>
        <button class="nav-btn" onclick="prevSlide()" title="Previous">❮</button>
        <button class="nav-btn" onclick="nextSlide()" title="Next">❯</button>
    </div>

    <script>
        let currentSlide = 0;
        const slides = document.querySelectorAll('.slide');
        const progress = document.getElementById('progress');
        const countDisplay = document.getElementById('slideCount');

        function updateDeck() {
            slides.forEach((s, i) => {
                s.classList.toggle('active', i === currentSlide);
            });
            const pWidth = ((currentSlide + 1) / slides.length) * 100;
            progress.style.width = pWidth + '%';
            countDisplay.innerText = `${currentSlide + 1} / ${slides.length}`;
        }

        function nextSlide() {
            if (currentSlide < slides.length - 1) {
                currentSlide++;
                updateDeck();
            }
        }

        function prevSlide() {
            if (currentSlide > 0) {
                currentSlide--;
                updateDeck();
            }
        }

        function downloadHTML() {
            const content = document.documentElement.outerHTML;
            const blob = new Blob([content], {type: 'text/html'});
            const a = document.createElement('a');
            a.href = URL.createObjectURL(blob);
            a.download = '2026_Strategic_Meeting_v1.1.html';
            a.click();
        }

        window.addEventListener('keydown', e => {
            if (e.key === 'ArrowRight' || e.key === ' ') nextSlide();
            if (e.key === 'ArrowLeft') prevSlide();
        });

        // Initialize
        updateDeck();
    </script>
</body>
</html>
