<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>考研英语备考定制化工具</title>
    <style>
        /* 基础重置与字体 */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif;
            -webkit-tap-highlight-color: transparent;
        }
        
        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: #333;
            line-height: 1.6;
            min-height: 100vh;
            padding: 10px;
            overflow-x: hidden;
        }
        
        .container {
            max-width: 800px;
            margin: 0 auto 20px;
            background: rgba(255, 255, 255, 0.95);
            border-radius: 16px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
            overflow: hidden;
            backdrop-filter: blur(10px);
        }
        
        /* 头部样式 */
        header {
            background: linear-gradient(135deg, #4b6cb7, #182848);
            color: white;
            padding: 25px 20px;
            text-align: center;
            position: relative;
        }
        
        h1 {
            font-size: clamp(1.5rem, 5vw, 2.2rem);
            margin-bottom: 8px;
            font-weight: 700;
        }
        
        .subtitle {
            font-size: clamp(0.9rem, 3vw, 1.1rem);
            opacity: 0.9;
            margin-bottom: 0;
        }
        
        /* 进度条容器 */
        .progress-container {
            background: rgba(255, 255, 255, 0.15);
            border-radius: 10px;
            padding: 12px 15px;
            margin-top: 20px;
            backdrop-filter: blur(5px);
        }
        
        .progress-bar {
            height: 8px;
            background: rgba(255, 255, 255, 0.3);
            border-radius: 4px;
            overflow: hidden;
            margin-bottom: 8px;
        }
        
        .progress {
            height: 100%;
            background: #4cd964;
            width: 25%;
            transition: width 0.5s ease;
            border-radius: 4px;
        }
        
        #progress-text {
            font-size: 0.85rem;
            opacity: 0.9;
        }
        
        /* 内容区域 */
        .content {
            padding: 25px 20px;
        }
        
        .section {
            display: none;
            animation: fadeIn 0.4s ease;
        }
        
        .active {
            display: block;
        }
        
        h2 {
            color: #2c3e50;
            margin-bottom: 20px;
            padding-bottom: 12px;
            border-bottom: 2px solid #f0f2f5;
            font-size: clamp(1.3rem, 4vw, 1.6rem);
        }
        
        .test-intro {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 12px;
            margin-bottom: 25px;
            border-left: 4px solid #4b6cb7;
        }
        
        /* 测试选项网格 */
        .test-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
            gap: 15px;
            margin: 25px 0;
        }
        
        .test-option {
            background: white;
            border: 2px solid #e1e5eb;
            border-radius: 12px;
            padding: 20px 10px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }
        
        .test-option:hover {
            border-color: #4b6cb7;
            transform: translateY(-3px);
            box-shadow: 0 7px 15px rgba(0, 0, 0, 0.1);
        }
        
        .test-option.selected {
            border-color: #4b6cb7;
            background: #f0f4ff;
        }
        
        .test-icon {
            font-size: 2.2rem;
            margin-bottom: 12px;
            color: #4b6cb7;
        }
        
        .test-option h3 {
            font-size: 1.1rem;
            margin-bottom: 8px;
            color: #2d3748;
        }
        
        .test-option p {
            font-size: 0.85rem;
            color: #718096;
            line-height: 1.4;
        }
        
        /* 测试区域通用样式 */
        .test-area {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 12px;
            margin: 20px 0;
            border: 1px solid #e9ecef;
        }
        
        .question {
            font-size: 1.1rem;
            font-weight: 600;
            margin-bottom: 20px;
            color: #2d3748;
            line-height: 1.5;
        }
        
        .options {
            display: grid;
            grid-template-columns: 1fr;
            gap: 12px;
            margin: 25px 0;
        }
        
        @media (min-width: 480px) {
            .options {
                grid-template-columns: 1fr 1fr;
            }
        }
        
        .option {
            padding: 16px 15px;
            background: white;
            border: 2px solid #e2e8f0;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.2s ease;
            font-size: 1rem;
            text-align: left;
        }
        
        .option:hover {
            border-color: #4b6cb7;
            background: #f8faff;
        }
        
        .option.selected {
            background: #e8f4ff;
            border-color: #4b6cb7;
            color: #2c5aa0;
            font-weight: 600;
        }
        
        .progress-text {
            text-align: center;
            font-size: 0.9rem;
            color: #718096;
            margin-top: 15px;
        }
        
        /* 写作测试特定样式 */
        .writing-prompt {
            background: white;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 20px;
            border-left: 4px solid #4b6cb7;
        }
        
        textarea {
            width: 100%;
            min-height: 150px;
            padding: 15px;
            border: 2px solid #e2e8f0;
            border-radius: 8px;
            font-size: 1rem;
            resize: vertical;
            margin-bottom: 15px;
        }
        
        textarea:focus {
            outline: none;
            border-color: #4b6cb7;
        }
        
        .word-count {
            text-align: right;
            font-size: 0.9rem;
            color: #718096;
            margin-bottom: 15px;
        }
        
        /* 按钮样式 */
        .btn {
            display: inline-block;
            background: linear-gradient(135deg, #4b6cb7, #182848);
            color: white;
            border: none;
            padding: 14px 28px;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-align: center;
            width: 100%;
            margin: 8px 0;
        }
        
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 7px 14px rgba(0, 0, 0, 0.15);
        }
        
        .btn:active {
            transform: translateY(0);
        }
        
        .btn-secondary {
            background: #6c757d;
        }
        
        .btn:disabled {
            background: #a0aec0;
            cursor: not-allowed;
            transform: none;
            box-shadow: none;
        }
        
        .btn-container {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin-top: 30px;
        }
        
        @media (min-width: 480px) {
            .btn-container {
                flex-direction: row;
                justify-content: space-between;
            }
            
            .btn {
                width: auto;
            }
        }
        
        /* AI评估区域 */
        .ai-evaluation {
            background: #f0f9ff;
            border: 1px solid #bae6fd;
            border-radius: 10px;
            padding: 20px;
            margin: 20px 0;
        }
        
        .ai-header {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
        }
        
        .ai-icon {
            font-size: 1.5rem;
            margin-right: 10px;
        }
        
        .ai-content {
            line-height: 1.6;
        }
        
        .ai-loading {
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }
        
        .spinner {
            width: 24px;
            height: 24px;
            border: 3px solid rgba(75, 108, 183, 0.3);
            border-radius: 50%;
            border-top-color: #4b6cb7;
            animation: spin 1s ease-in-out infinite;
            margin-right: 10px;
        }
        
        @keyframes spin {
            to { transform: rotate(360deg); }
        }
        
        /* 结果容器 */
        .result-container {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 12px;
            margin: 20px 0;
            border-left: 4px solid #4b6cb7;
        }
        
        .level-badge {
            display: inline-block;
            padding: 10px 20px;
            border-radius: 50px;
            font-weight: 700;
            margin-bottom: 15px;
            font-size: 1.1rem;
        }
        
        .level-weak {
            background: #ffebee;
            color: #c62828;
        }
        
        .level-basic {
            background: #fff3e0;
            color: #ef6c00;
        }
        
        .level-good {
            background: #e8f5e9;
            color: #2e7d32;
        }
        
        .level-excellent {
            background: #e3f2fd;
            color: #1565c0;
        }
        
        /* 计划部分 */
        .plan-section {
            margin: 25px 0;
        }
        
        .plan-card {
            background: white;
            border-radius: 12px;
            padding: 20px;
            margin: 18px 0;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
            border-left: 4px solid #4b6cb7;
            transition: transform 0.3s ease;
        }
        
        .plan-card:hover {
            transform: translateY(-3px);
        }
        
        .plan-title {
            font-weight: 700;
            margin-bottom: 12px;
            color: #2c3e50;
            font-size: 1.2rem;
            display: flex;
            align-items: center;
        }
        
        .plan-details {
            margin-left: 5px;
        }
        
        .plan-details ul {
            padding-left: 20px;
        }
        
        .plan-details li {
            margin-bottom: 10px;
            line-height: 1.5;
        }
        
        /* 微信提示 */
        .wechat-tip {
            background: #fff8e1;
            border: 1px solid #ffd54f;
            border-radius: 8px;
            padding: 15px;
            margin: 20px 0;
            text-align: center;
            font-size: 0.9rem;
            color: #e65100;
        }
        
        /* 页脚 */
        footer {
            text-align: center;
            padding: 20px;
            color: #6c757d;
            font-size: 0.85rem;
            border-top: 1px solid #eaecef;
            margin-top: 30px;
        }
        
        /* 动画 */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        /* 移动端特定调整 */
        @media (max-width: 480px) {
            .container {
                border-radius: 12px;
            }
            
            header {
                padding: 20px 15px;
            }
            
            .content {
                padding: 20px 15px;
            }
            
            .test-grid {
                grid-template-columns: 1fr;
            }
            
            .test-area {
                padding: 15px;
            }
            
            .question {
                font-size: 1rem;
            }
            
            .result-container {
                padding: 20px 15px;
            }
            
            .plan-card {
                padding: 15px;
            }
        }
        
        /* 防止横屏时字体过大 */
        @media (max-width: 480px) and (orientation: landscape) {
            body {
                font-size: 14px;
            }
            
            .container {
                margin: 5px auto;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>考研英语备考定制化工具</h1>
            <p class="subtitle">通过科学评估，获取您的个性化备考方案</p>
            <div class="progress-container">
                <div class="progress-bar">
                    <div class="progress" id="progress"></div>
                </div>
                <p id="progress-text">步骤 1 / 6</p>
            </div>
        </header>
        
        <div class="content">
            <!-- 欢迎页面 -->
            <div class="section active" id="welcome">
                <h2>欢迎使用考研英语备考定制化工具</h2>
                <div class="test-intro">
                    <p>本工具将通过一系列评估测试，了解您当前的英语水平，并为您生成完全个性化的考研英语备考方案。</p>
                    <p>整个过程大约需要5-10分钟，请根据您的实际情况回答。</p>
                </div>
                <div class="wechat-tip">
                    <strong>温馨提示：</strong> 如果您在微信中打开，请点击右上角"..."选择在浏览器中打开，以获得最佳体验。
                </div>
                <button class="btn" id="start-btn">开始评估</button>
            </div>
            
            <!-- 测试选择页面 -->
            <div class="section" id="test-selection">
                <h2>选择您希望进行的评估测试</h2>
                <p>请选择您希望进行的测试类型（建议全选以获得最准确评估）：</p>
                
                <div class="test-grid">
                    <div class="test-option" data-test="vocab">
                        <div class="test-icon">📚</div>
                        <h3>词汇量测试</h3>
                        <p>评估您的词汇掌握程度</p>
                    </div>
                    
                    <div class="test-option" data-test="grammar">
                        <div class="test-icon">📝</div>
                        <h3>语法能力测试</h3>
                        <p>评估您的语法和句子结构理解</p>
                    </div>
                    
                    <div class="test-option" data-test="reading">
                        <div class="test-icon">📖</div>
                        <h3>阅读理解测试</h3>
                        <p>评估您的阅读理解能力</p>
                    </div>
                    
                    <div class="test-option" data-test="writing">
                        <div class="test-icon">✏️</div>
                        <h3>写作能力评估</h3>
                        <p>评估您的写作表达能力</p>
                    </div>
                </div>
                
                <div class="btn-container">
                    <button class="btn btn-secondary" id="back-to-welcome">返回</button>
                    <button class="btn" id="confirm-tests">确认选择</button>
                </div>
            </div>
            
            <!-- 词汇测试页面 -->
            <div class="section" id="vocab-test">
                <h2>词汇量测试</h2>
                <p>请选择下列单词的正确中文意思：</p>
                
                <div class="test-area">
                    <div class="question" id="current-word">accumulate</div>
                    
                    <div class="options" id="vocab-options">
                        <div class="option" data-correct="false">放弃</div>
                        <div class="option" data-correct="true">积累</div>
                        <div class="option" data-correct="false">加速</div>
                        <div class="option" data-correct="false">准确</div>
                    </div>
                    
                    <p class="progress-text" id="vocab-progress">题目 1/10</p>
                </div>
                
                <div class="btn-container">
                    <button class="btn btn-secondary" id="back-to-selection">返回</button>
                    <button class="btn" id="next-vocab">下一题</button>
                </div>
            </div>
            
            <!-- 语法测试页面 -->
            <div class="section" id="grammar-test">
                <h2>语法能力测试</h2>
                <p>请选择最合适的选项完成句子：</p>
                
                <div class="test-area">
                    <div class="question" id="current-grammar-question">If I ______ you, I would accept the job offer.</div>
                    
                    <div class="options" id="grammar-options">
                        <div class="option" data-correct="false">am</div>
                        <div class="option" data-correct="true">were</div>
                        <div class="option" data-correct="false">was</div>
                        <div class="option" data-correct="false">be</div>
                    </div>
                    
                    <p class="progress-text" id="grammar-progress">题目 1/8</p>
                </div>
                
                <div class="btn-container">
                    <button class="btn btn-secondary" id="back-to-vocab">返回</button>
                    <button class="btn" id="next-grammar">下一题</button>
                </div>
            </div>
            
            <!-- 阅读测试页面 -->
            <div class="section" id="reading-test">
                <h2>阅读理解测试</h2>
                <p>请阅读以下短文并回答问题：</p>
                
                <div class="test-area">
                    <div class="reading-passage" id="current-passage">
                        Climate change is one of the most pressing issues facing humanity today. The scientific consensus is clear that human activities, particularly the burning of fossil fuels, are the primary driver of recent global warming. This has led to a range of impacts, including rising sea levels, more frequent and intense extreme weather events, and disruptions to ecosystems worldwide. Addressing climate change requires a concerted global effort to reduce greenhouse gas emissions and transition to renewable energy sources.
                    </div>
                    
                    <div class="question" id="current-reading-question">What is identified as the main cause of recent global warming?</div>
                    
                    <div class="options" id="reading-options">
                        <div class="option" data-correct="false">Natural climate cycles</div>
                        <div class="option" data-correct="true">Human activities</div>
                        <div class="option" data-correct="false">Solar radiation</div>
                        <div class="option" data-correct="false">Volcanic eruptions</div>
                    </div>
                    
                    <p class="progress-text" id="reading-progress">题目 1/5</p>
                </div>
                
                <div class="btn-container">
                    <button class="btn btn-secondary" id="back-to-grammar">返回</button>
                    <button class="btn" id="next-reading">下一题</button>
                </div>
            </div>
            
            <!-- 写作测试页面 -->
            <div class="section" id="writing-test">
                <h2>写作能力评估</h2>
                <p>请根据以下提示，写一篇不少于120词的短文：</p>
                
                <div class="test-area">
                    <div class="writing-prompt" id="writing-prompt">
                        Some people believe that technology has made our lives more convenient, while others argue that it has created more problems than it has solved. Discuss both views and give your own opinion.
                    </div>
                    
                    <textarea id="writing-response" placeholder="请在此处输入您的回答..."></textarea>
                    
                    <div class="word-count">字数: <span id="word-count">0</span></div>
                    
                    <div class="ai-evaluation" id="writing-ai-eval" style="display: none;">
                        <div class="ai-header">
                            <div class="ai-icon">🤖</div>
                            <h3>AI评估</h3>
                        </div>
                        <div class="ai-content" id="writing-ai-content">
                            <!-- AI评估内容将在这里显示 -->
                        </div>
                    </div>
                </div>
                
                <div class="btn-container">
                    <button class="btn btn-secondary" id="back-to-reading">返回</button>
                    <button class="btn" id="submit-writing">提交并获取AI评估</button>
                </div>
            </div>
            
            <!-- 结果页面 -->
            <div class="section" id="results">
                <h2>您的评估结果与定制方案</h2>
                
                <div class="result-container">
                    <div class="level-badge level-basic" id="level-badge">基础水平</div>
                    <p id="level-description">根据测试结果，您的英语处于基础水平，有一定的词汇和语法基础，但在复杂结构和表达上仍需加强。</p>
                    
                    <div id="score-breakdown">
                        <p><strong>测试得分详情：</strong></p>
                        <ul>
                            <li>词汇量测试: <span id="vocab-score">6/10</span></li>
                            <li>语法能力: <span id="grammar-score">5/8</span></li>
                            <li>阅读理解: <span id="reading-score">3/5</span></li>
                            <li>写作能力: <span id="writing-score">AI评估中...</span></li>
                        </ul>
                    </div>
                </div>
                
                <div class="ai-evaluation" id="final-ai-eval">
                    <div class="ai-header">
                        <div class="ai-icon">🤖</div>
                        <h3>AI综合评估与建议</h3>
                    </div>
                    <div class="ai-content" id="final-ai-content">
                        <div class="ai-loading">
                            <div class="spinner"></div>
                            <span>AI正在分析您的测试结果，请稍候...</span>
                        </div>
                    </div>
                </div>
                
                <div class="plan-section">
                    <h3>您的个性化备考方案</h3>
                    
                    <div class="plan-card">
                        <div class="plan-title">📅 75天冲刺计划 (10月-12月)</div>
                        <div class="plan-details">
                            <p><strong>核心策略：</strong>夯实核心，技巧启蒙</p>
                            <p><strong>每日学习时间：</strong>3-4小时</p>
                        </div>
                    </div>
                    
                    <div class="plan-card">
                        <div class="plan-title">📚 词汇攻坚计划</div>
                        <div class="plan-details">
                            <ul>
                                <li>每日背诵100个高频词，使用《考研词汇闪过》</li>
                                <li>重点掌握高频词和中频词，约2200个</li>
                                <li>通过真题阅读收集生词本，强化记忆</li>
                                <li>使用艾宾浩斯记忆法进行复习</li>
                            </ul>
                        </div>
                    </div>
                    
                    <div class="plan-card">
                        <div class="plan-title">📖 阅读理解训练</div>
                        <div class="plan-details">
                            <ul>
                                <li>每日精读1篇真题文章，限时20分钟</li>
                                <li>分析文章结构，总结段落大意</li>
                                <li>重点学习同义替换和长难句分析</li>
                                <li>每周完成2套完整阅读模拟题</li>
                            </ul>
                        </div>
                    </div>
                    
                    <div class="plan-card">
                        <div class="plan-title">✍️ 写作能力提升</div>
                        <div class="plan-details">
                            <ul>
                                <li>每周背诵1篇优秀范文，分析结构</li>
                                <li>积累20个高级句型和15个亮点词汇</li>
                                <li>每周完成2篇作文（1大1小）</li>
                                <li>寻找老师或学长批改，获取反馈</li>
                            </ul>
                        </div>
                    </div>
                    
                    <div class="plan-card">
                        <div class="plan-title">⏱️ 每日学习时间表示例</div>
                        <div class="plan-details">
                            <ul>
                                <li>早晨 (1h): 词汇记忆与复习</li>
                                <li>上午 (1.5h): 真题训练与解析</li>
                                <li>下午 (1h): 专项技能训练（阅读/写作）</li>
                                <li>晚上 (0.5h): 错题复盘与计划调整</li>
                            </ul>
                        </div>
                    </div>
                </div>
                
                <div class="btn-container">
                    <button class="btn btn-secondary" id="restart">重新评估</button>
                    <button class="btn" id="save-plan">保存方案</button>
                </div>
            </div>
        </div>
        
        <footer>
            <p>考研英语备考定制化工具 © 2023 | 本工具仅供参考，实际备考请结合个人情况调整</p>
        </footer>
    </div>

    <script>
        // 当前步骤和进度
        let currentStep = 1;
        const totalSteps = 6;
        const progressBar = document.getElementById('progress');
        const progressText = document.getElementById('progress-text');
        
        // 更新进度条
        function updateProgress() {
            const progressPercentage = (currentStep / totalSteps) * 100;
            progressBar.style.width = `${progressPercentage}%`;
            progressText.textContent = `步骤 ${currentStep} / ${totalSteps}`;
        }
        
        // 显示指定步骤
        function showStep(stepNumber) {
            document.querySelectorAll('.section').forEach(section => {
                section.classList.remove('active');
            });
            
            document.getElementById(getStepId(stepNumber)).classList.add('active');
            currentStep = stepNumber;
            updateProgress();
            
            // 滚动到顶部
            window.scrollTo(0, 0);
        }
        
        // 获取步骤ID
        function getStepId(stepNumber) {
            switch(stepNumber) {
                case 1: return 'welcome';
                case 2: return 'test-selection';
                case 3: return 'vocab-test';
                case 4: return 'grammar-test';
                case 5: return 'reading-test';
                case 6: return 'writing-test';
                case 7: return 'results';
                default: return 'welcome';
            }
        }
        
        // 词汇测试数据
        const vocabWords = [
            { word: "accumulate", correct: "积累", options: ["放弃", "积累", "加速", "准确"] },
            { word: "ambiguous", correct: "模糊的", options: ["模糊的", "雄心勃勃的", "模棱两可的", "模特的"] },
            { word: "comprehensive", correct: "全面的", options: ["理解的", "压缩的", "全面的", "理解的"] },
            { word: "deteriorate", correct: "恶化", options: ["决定", "恶化", "检测", "确定"] },
            { word: "fluctuate", correct: "波动", options: ["流动", "波动", "影响", "浮动"] },
            { word: "hypothesis", correct: "假设", options: ["低血压", "假设", "歇斯底里", "低血糖"] },
            { word: "integrity", correct: "正直", options: ["集成", "整体", "正直", "智慧"] },
            { word: "paradigm", correct: "范例", options: ["游行", "范例", "段落", "悖论"] },
            { word: "simultaneous", correct: "同时的", options: ["相似的", "简单的", "同时的", "模拟的"] },
            { word: "versatile", correct: "多才多艺的", options: ["多才多艺的", "垂直的", "诗歌的", "多样的"] }
        ];
        
        // 语法测试数据
        const grammarQuestions = [
            {
                question: "If I ______ you, I would accept the job offer.",
                correct: "were",
                options: ["am", "were", "was", "be"]
            },
            {
                question: "By the time we arrived, the movie ______ already started.",
                correct: "had",
                options: ["has", "had", "have", "having"]
            },
            {
                question: "Neither of the candidates ______ qualified for the position.",
                correct: "is",
                options: ["are", "is", "were", "have been"]
            },
            {
                question: "She suggested that he ______ a doctor.",
                correct: "see",
                options: ["sees", "see", "saw", "would see"]
            },
            {
                question: "The company, along with its subsidiaries, ______ to expand overseas.",
                correct: "plans",
                options: ["plan", "plans", "planning", "are planning"]
            },
            {
                question: "If she ______ harder, she would have passed the exam.",
                correct: "had studied",
                options: ["studied", "had studied", "would study", "has studied"]
            },
            {
                question: "Not only ______ intelligent but also hardworking.",
                correct: "is he",
                options: ["he is", "is he", "he does", "does he"]
            },
            {
                question: "I wish I ______ to the party last night.",
                correct: "had gone",
                options: ["went", "had gone", "have gone", "would go"]
            }
        ];
        
        // 阅读测试数据
        const readingTests = [
            {
                passage: "Climate change is one of the most pressing issues facing humanity today. The scientific consensus is clear that human activities, particularly the burning of fossil fuels, are the primary driver of recent global warming. This has led to a range of impacts, including rising sea levels, more frequent and intense extreme weather events, and disruptions to ecosystems worldwide. Addressing climate change requires a concerted global effort to reduce greenhouse gas emissions and transition to renewable energy sources.",
                question: "What is identified as the main cause of recent global warming?",
                correct: "Human activities",
                options: ["Natural climate cycles", "Human activities", "Solar radiation", "Volcanic eruptions"]
            },
            {
                passage: "The Industrial Revolution marked a major turning point in history. Beginning in Britain in the late 18th century, it transformed predominantly agrarian, rural societies into industrialized, urban ones. New manufacturing processes led to the creation of factories and mass production. This period saw the development of new technologies, such as the steam engine, which revolutionized transportation and industry. While the Industrial Revolution brought about significant economic growth, it also resulted in challenging working conditions and environmental pollution.",
                question: "Where did the Industrial Revolution begin?",
                correct: "Britain",
                options: ["France", "Britain", "Germany", "United States"]
            },
            {
                passage: "Artificial intelligence (AI) is rapidly transforming various aspects of our lives. From voice assistants to recommendation algorithms, AI technologies are becoming increasingly integrated into daily activities. While AI offers numerous benefits, such as improved efficiency and personalized experiences, it also raises important ethical questions. Concerns about privacy, job displacement, and algorithmic bias have prompted calls for greater regulation and oversight of AI development and deployment.",
                question: "What is mentioned as a concern related to AI?",
                correct: "Job displacement",
                options: ["Improved efficiency", "Job displacement", "Personalized experiences", "Voice assistants"]
            },
            {
                passage: "The concept of lifelong learning has gained prominence in the 21st century. In today's rapidly changing world, the knowledge and skills acquired during formal education may become outdated relatively quickly. Lifelong learning emphasizes the continuous development of skills and knowledge throughout one's life. This approach helps individuals adapt to changing job markets, pursue personal interests, and maintain cognitive health as they age.",
                question: "Why has lifelong learning gained importance?",
                correct: "Rapidly changing world",
                options: ["Government requirements", "Rapidly changing world", "University policies", "Parental expectations"]
            },
            {
                passage: "Renewable energy sources, such as solar and wind power, are becoming increasingly cost-competitive with traditional fossil fuels. Advances in technology have significantly reduced the cost of producing electricity from these sources. Many countries are investing in renewable energy infrastructure to reduce their carbon footprints and enhance energy security. The transition to renewables also creates new job opportunities in manufacturing, installation, and maintenance of clean energy systems.",
                question: "What is mentioned as an advantage of renewable energy?",
                correct: "Creates new job opportunities",
                options: ["Higher electricity costs", "Creates new job opportunities", "Less reliable than fossil fuels", "Requires more land use"]
            }
        ];
        
        // 测试状态
        let currentVocabIndex = 0;
        let currentGrammarIndex = 0;
        let currentReadingIndex = 0;
        let vocabScore = 0;
        let grammarScore = 0;
        let readingScore = 0;
        let selectedTests = [];
        
        // 初始化词汇测试
        function initVocabTest() {
            currentVocabIndex = 0;
            vocabScore = 0;
            showVocabQuestion();
        }
        
        // 显示当前词汇问题
        function showVocabQuestion() {
            const wordData = vocabWords[currentVocabIndex];
            document.getElementById('current-word').textContent = wordData.word;
            
            const optionsContainer = document.getElementById('vocab-options');
            optionsContainer.innerHTML = '';
            
            wordData.options.forEach(option => {
                const isCorrect = option === wordData.correct;
                const optionElement = document.createElement('div');
                optionElement.className = 'option';
                optionElement.textContent = option;
                optionElement.dataset.correct = isCorrect;
                
                optionElement.addEventListener('click', function() {
                    document.querySelectorAll('#vocab-options .option').forEach(opt => {
                        opt.classList.remove('selected');
                    });
                    this.classList.add('selected');
                });
                
                optionsContainer.appendChild(optionElement);
            });
            
            document.getElementById('vocab-progress').textContent = `题目 ${currentVocabIndex + 1}/${vocabWords.length}`;
        }
        
        // 初始化语法测试
        function initGrammarTest() {
            currentGrammarIndex = 0;
            grammarScore = 0;
            showGrammarQuestion();
        }
        
        // 显示当前语法问题
        function showGrammarQuestion() {
            const questionData = grammarQuestions[currentGrammarIndex];
            document.getElementById('current-grammar-question').textContent = questionData.question;
            
            const optionsContainer = document.getElementById('grammar-options');
            optionsContainer.innerHTML = '';
            
            questionData.options.forEach(option => {
                const isCorrect = option === questionData.correct;
                const optionElement = document.createElement('div');
                optionElement.className = 'option';
                optionElement.textContent = option;
                optionElement.dataset.correct = isCorrect;
                
                optionElement.addEventListener('click', function() {
                    document.querySelectorAll('#grammar-options .option').forEach(opt => {
                        opt.classList.remove('selected');
                    });
                    this.classList.add('selected');
                });
                
                optionsContainer.appendChild(optionElement);
            });
            
            document.getElementById('grammar-progress').textContent = `题目 ${currentGrammarIndex + 1}/${grammarQuestions.length}`;
        }
        
        // 初始化阅读测试
        function initReadingTest() {
            currentReadingIndex = 0;
            readingScore = 0;
            showReadingQuestion();
        }
        
        // 显示当前阅读问题
        function showReadingQuestion() {
            const readingData = readingTests[currentReadingIndex];
            document.getElementById('current-passage').textContent = readingData.passage;
            document.getElementById('current-reading-question').textContent = readingData.question;
            
            const optionsContainer = document.getElementById('reading-options');
            optionsContainer.innerHTML = '';
            
            readingData.options.forEach(option => {
                const isCorrect = option === readingData.correct;
                const optionElement = document.createElement('div');
                optionElement.className = 'option';
                optionElement.textContent = option;
                optionElement.dataset.correct = isCorrect;
                
                optionElement.addEventListener('click', function() {
                    document.querySelectorAll('#reading-options .option').forEach(opt => {
                        opt.classList.remove('selected');
                    });
                    this.classList.add('selected');
                });
                
                optionsContainer.appendChild(optionElement);
            });
            
            document.getElementById('reading-progress').textContent = `题目 ${currentReadingIndex + 1}/${readingTests.length}`;
        }
        
        // 获取AI评估 (模拟函数)
        function getAIEvaluation(testScores, writingSample) {
            return new Promise((resolve) => {
                // 模拟API调用延迟
                setTimeout(() => {
                    // 在实际应用中，这里应该调用真实的大模型API
                    // 以下是模拟的AI评估结果
                    const evaluations = [
                        "基于您的测试结果，我发现您在基础词汇和语法方面有一定掌握，但在复杂句式和学术写作方面需要加强。建议您重点关注考研英语真题中的长难句分析和写作模板练习。",
                        "您的阅读理解能力表现中等，能够理解文章主旨但细节把握不够准确。建议加强精读训练，特别是学术类文章的阅读。写作方面需要更多练习来提升逻辑结构和语言表达的准确性。",
                        "综合评估显示您具备考研英语的基本能力，但需要在有限时间内提升答题效率和准确性。建议制定严格的时间管理计划，并进行模拟考试训练。",
                        "您的英语基础较为扎实，但在高级词汇和复杂语法结构方面仍有提升空间。推荐使用专门的考研英语备考资料，并加强写作练习以获得更高分数。"
                    ];
                    
                    const randomEvaluation = evaluations[Math.floor(Math.random() * evaluations.length)];
                    resolve(randomEvaluation);
                }, 2000);
            });
        }
        
        // 获取写作AI评估
        function getWritingAIEvaluation(writingText) {
            return new Promise((resolve) => {
                // 模拟API调用延迟
                setTimeout(() => {
                    // 在实际应用中，这里应该调用真实的大模型API
                    // 以下是模拟的写作评估结果
                    const writingEvaluations = [
                        `您的写作展示了基本的英语表达能力，能够清晰地陈述观点。但需要注意以下几点改进：\n\n1. 语法准确性：文中存在几处语法错误，特别是时态和主谓一致方面\n2. 词汇多样性：可以尝试使用更丰富的词汇表达相同的意思\n3. 结构组织：文章结构可以更加清晰，建议使用更多的过渡词\n4. 论点展开：可以更深入地展开您的观点，提供更多具体例子\n\n总体而言，这是一篇合格的作文，但通过针对性练习可以显著提高分数。`,
                        `您的写作表现出良好的逻辑思维和观点表达能力。主要优势包括：\n\n1. 观点明确：能够清晰地表达自己的立场\n2. 结构合理：文章有基本的结构框架\n3. 语言流畅：大部分句子通顺易懂\n\n需要改进的方面：\n1. 高级词汇：可以增加一些学术词汇和短语\n2. 复杂句式：尝试使用更多样的句子结构\n3. 细节支持：为论点提供更多具体证据和例子\n\n继续练习，特别是模拟真题写作，将有助于提高您的写作水平。`
                    ];
                    
                    const randomEvaluation = writingEvaluations[Math.floor(Math.random() * writingEvaluations.length)];
                    resolve(randomEvaluation);
                }, 3000);
            });
        }
        
        // 事件监听器
        document.getElementById('start-btn').addEventListener('click', function() {
            showStep(2);
        });
        
        document.getElementById('back-to-welcome').addEventListener('click', function() {
            showStep(1);
        });
        
        document.getElementById('confirm-tests').addEventListener('click', function() {
            // 获取用户选择的测试
            selectedTests = [];
            document.querySelectorAll('.test-option.selected').forEach(option => {
                selectedTests.push(option.dataset.test);
            });
            
            if (selectedTests.length === 0) {
                alert('请至少选择一个测试类型！');
                return;
            }
            
            // 按顺序开始第一个测试
            if (selectedTests.includes('vocab')) {
                initVocabTest();
                showStep(3);
            } else if (selectedTests.includes('grammar')) {
                initGrammarTest();
                showStep(4);
            } else if (selectedTests.includes('reading')) {
                initReadingTest();
                showStep(5);
            } else if (selectedTests.includes('writing')) {
                showStep(6);
            }
        });
        
        document.getElementById('back-to-selection').addEventListener('click', function() {
            showStep(2);
        });
        
        document.getElementById('next-vocab').addEventListener('click', function() {
            // 检查是否已选择答案
            const selectedOption = document.querySelector('#vocab-options .option.selected');
            if (!selectedOption) {
                alert('请选择一个答案！');
                return;
            }
            
            // 记录得分
            if (selectedOption.dataset.correct === "true") {
                vocabScore++;
            }
            
            if (currentVocabIndex < vocabWords.length - 1) {
                currentVocabIndex++;
                showVocabQuestion();
            } else {
                // 词汇测试完成，进入下一个测试或结果页面
                if (selectedTests.includes('grammar')) {
                    initGrammarTest();
                    showStep(4);
                } else if (selectedTests.includes('reading')) {
                    initReadingTest();
                    showStep(5);
                } else if (selectedTests.includes('writing')) {
                    showStep(6);
                } else {
                    showResults();
                    showStep(7);
                }
            }
        });
        
        document.getElementById('back-to-vocab').addEventListener('click', function() {
            showStep(3);
        });
        
        document.getElementById('next-grammar').addEventListener('click', function() {
            // 检查是否已选择答案
            const selectedOption = document.querySelector('#grammar-options .option.selected');
            if (!selectedOption) {
                alert('请选择一个答案！');
                return;
            }
            
            // 记录得分
            if (selectedOption.dataset.correct === "true") {
                grammarScore++;
            }
            
            if (currentGrammarIndex < grammarQuestions.length - 1) {
                currentGrammarIndex++;
                showGrammarQuestion();
            } else {
                // 语法测试完成，进入下一个测试或结果页面
                if (selectedTests.includes('reading')) {
                    initReadingTest();
                    showStep(5);
                } else if (selectedTests.includes('writing')) {
                    showStep(6);
                } else {
                    showResults();
                    showStep(7);
                }
            }
        });
        
        document.getElementById('back-to-grammar').addEventListener('click', function() {
            showStep(4);
        });
        
        document.getElementById('next-reading').addEventListener('click', function() {
            // 检查是否已选择答案
            const selectedOption = document.querySelector('#reading-options .option.selected');
            if (!selectedOption) {
                alert('请选择一个答案！');
                return;
            }
            
            // 记录得分
            if (selectedOption.dataset.correct === "true") {
                readingScore++;
            }
            
            if (currentReadingIndex < readingTests.length - 1) {
                currentReadingIndex++;
                showReadingQuestion();
            } else {
                // 阅读测试完成，进入下一个测试或结果页面
                if (selectedTests.includes('writing')) {
                    showStep(6);
                } else {
                    showResults();
                    showStep(7);
                }
            }
        });
        
        document.getElementById('back-to-reading').addEventListener('click', function() {
            showStep(5);
        });
        
        // 写作字数统计
        document.getElementById('writing-response').addEventListener('input', function() {
            const wordCount = this.value.trim().split(/\s+/).filter(word => word.length > 0).length;
            document.getElementById('word-count').textContent = wordCount;
        });
        
        document.getElementById('submit-writing').addEventListener('click', function() {
            const writingText = document.getElementById('writing-response').value.trim();
            
            if (writingText.length === 0) {
                alert('请先完成写作内容！');
                return;
            }
            
            const wordCount = writingText.split(/\s+/).filter(word => word.length > 0).length;
            if (wordCount < 120) {
                alert('您的作文字数不足120词，请继续完善！');
                return;
            }
            
            // 禁用按钮，显示加载状态
            this.disabled = true;
            this.textContent = 'AI评估中...';
            
            // 显示AI评估区域
            const aiEvalArea = document.getElementById('writing-ai-eval');
            aiEvalArea.style.display = 'block';
            aiEvalArea.innerHTML = `
                <div class="ai-header">
                    <div class="ai-icon">🤖</div>
                    <h3>AI评估</h3>
                </div>
                <div class="ai-content">
                    <div class="ai-loading">
                        <div class="spinner"></div>
                        <span>AI正在评估您的写作，请稍候...</span>
                    </div>
                </div>
            `;
            
            // 获取AI评估
            getWritingAIEvaluation(writingText).then(evaluation => {
                aiEvalArea.innerHTML = `
                    <div class="ai-header">
                        <div class="ai-icon">🤖</div>
                        <h3>AI写作评估</h3>
                    </div>
                    <div class="ai-content">
                        ${evaluation.replace(/\n/g, '<br>')}
                    </div>
                `;
                
                // 更新按钮状态
                this.disabled = false;
                this.textContent = '重新获取评估';
                
                // 显示查看结果按钮
                const newButton = document.createElement('button');
                newButton.className = 'btn';
                newButton.textContent = '查看完整评估结果';
                newButton.addEventListener('click', function() {
                    showResults();
                    showStep(7);
                });
                
                document.querySelector('.btn-container').appendChild(newButton);
            });
        });
        
        document.getElementById('restart').addEventListener('click', function() {
            showStep(1);
        });
        
        document.getElementById('save-plan').addEventListener('click', function() {
            alert('备考方案已保存！您可以截图或打印此页面。\n\n如需再次访问，请保存此链接：' + window.location.href);
        });
        
        // 测试选择
        document.querySelectorAll('.test-option').forEach(option => {
            option.addEventListener('click', function() {
                this.classList.toggle('selected');
            });
        });
        
        // 显示结果
        function showResults() {
            // 根据测试得分确定水平
            let totalScore = 0;
            let totalQuestions = 0;
            
            if (selectedTests.includes('vocab')) {
                totalScore += vocabScore;
                totalQuestions += vocabWords.length;
            }
            
            if (selectedTests.includes('grammar')) {
                totalScore += grammarScore;
                totalQuestions += grammarQuestions.length;
            }
            
            if (selectedTests.includes('reading')) {
                totalScore += readingScore;
                totalQuestions += readingTests.length;
            }
            
            const percentage = totalQuestions > 0 ? (totalScore / totalQuestions) * 100 : 0;
            
            let level, levelClass, levelDescription;
            
            if (percentage < 40) {
                level = "薄弱水平";
                levelClass = "level-weak";
                levelDescription = "根据测试结果，您的英语基础较为薄弱，需要从最核心的高频词汇和基础语法开始系统学习。";
            } else if (percentage < 65) {
                level = "基础水平";
                levelClass = "level-basic";
                levelDescription = "根据测试结果，您的英语处于基础水平，有一定的词汇和语法基础，但在复杂结构和表达上仍需加强。";
            } else if (percentage < 85) {
                level = "良好水平";
                levelClass = "level-good";
                levelDescription = "根据测试结果，您的英语处于良好水平，具备较好的词汇和语法基础，需要加强解题技巧和应试能力。";
            } else {
                level = "优秀水平";
                levelClass = "level-excellent";
                levelDescription = "根据测试结果，您的英语处于优秀水平，词汇和语法基础扎实，需要专注于解题技巧和冲刺高分。";
            }
            
            // 更新结果页面
            const levelBadge = document.getElementById('level-badge');
            levelBadge.textContent = level;
            levelBadge.className = `level-badge ${levelClass}`;
            
            document.getElementById('level-description').textContent = levelDescription;
            
            // 更新分数详情
            if (selectedTests.includes('vocab')) {
                document.getElementById('vocab-score').textContent = `${vocabScore}/${vocabWords.length}`;
            } else {
                document.getElementById('vocab-score').parentElement.style.display = 'none';
            }
            
            if (selectedTests.includes('grammar')) {
                document.getElementById('grammar-score').textContent = `${grammarScore}/${grammarQuestions.length}`;
            } else {
                document.getElementById('grammar-score').parentElement.style.display = 'none';
            }
            
            if (selectedTests.includes('reading')) {
                document.getElementById('reading-score').textContent = `${readingScore}/${readingTests.length}`;
            } else {
                document.getElementById('reading-score').parentElement.style.display = 'none';
            }
            
            if (!selectedTests.includes('writing')) {
                document.getElementById('writing-score').parentElement.style.display = 'none';
            }
            
            // 获取AI综合评估
            const testScores = {
                vocab: selectedTests.includes('vocab') ? vocabScore/vocabWords.length : null,
                grammar: selectedTests.includes('grammar') ? grammarScore/grammarQuestions.length : null,
                reading: selectedTests.includes('reading') ? readingScore/readingTests.length : null
            };
            
            const writingSample = document.getElementById('writing-response').value;
            
            getAIEvaluation(testScores, writingSample).then(evaluation => {
                document.getElementById('final-ai-content').innerHTML = evaluation;
            });
        }
        
        // 初始化
        updateProgress();
        
        // 防止缩放
        document.addEventListener('touchstart', function(event) {
            if (event.touches.length > 1) {
                event.preventDefault();
            }
        });
        
        let lastTouchEnd = 0;
        document.addEventListener('touchend', function(event) {
            const now = (new Date()).getTime();
            if (now - lastTouchEnd <= 300) {
                event.preventDefault();
            }
            lastTouchEnd = now;
        }, false);
    </script>
</body>
</html>
