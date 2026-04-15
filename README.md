[新建 文本文档.html](https://github.com/user-attachments/files/26749976/default.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JavaScript 基础练习 - 变量/类型/流程/函数</title>
    <style>
        body {
            font-family: 'Consolas', 'Monaco', monospace;
            max-width: 900px;
            margin: 20px auto;
            padding: 20px;
            background-color: #1e1e1e;
            color: #d4d4d4;
            line-height: 1.6;
        }
        .container {
            background: #2d2d2d;
            padding: 25px;
            border-radius: 8px;
            box-shadow: 0 0 15px rgba(0,0,0,0.3);
        }
        h1 {
            color: #569cd6;
            border-bottom: 2px solid #007acc;
            padding-bottom: 10px;
            margin-top: 0;
        }
        h2 {
            color: #4ec9b0;
            font-size: 1.3em;
            margin-top: 25px;
        }
        .code-block {
            background: #1e1e1e;
            border-left: 4px solid #007acc;
            padding: 15px;
            margin: 15px 0;
            border-radius: 4px;
            overflow-x: auto;
        }
        .output {
            background: #1e1e1e;
            border-left: 4px solid #4ec9b0;
            padding: 15px;
            margin: 15px 0;
            border-radius: 4px;
            color: #dcdcaa;
        }
        .highlight {
            color: #ce9178;
        }
        .type {
            color: #9cdcfe;
        }
        .btn {
            background: #007acc;
            color: white;
            border: none;
            padding: 10px 20px;
            margin: 10px 5px 10px 0;
            border-radius: 4px;
            cursor: pointer;
            font-size: 14px;
            transition: background 0.3s;
        }
        .btn:hover {
            background: #005a9e;
        }
        .info {
            color: #858585;
            font-size: 0.9em;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🚀 JavaScript 基础知识综合练习</h1>
        <p class="info">本页面涵盖：变量定义、数据类型、表达式运算、流程控制、函数定义与调用。</p >

        <button class="btn" onclick="runAll()">▶️ 运行所有练习</button>
        <button class="btn" onclick="clearOutput()">🧹 清空结果</button>

        <!-- 1. 变量定义与类型 -->
        <h2>1️⃣ 变量定义与数据类型</h2>
        <div class="code-block">
            <pre>// 1. 变量声明 (ES6+ 推荐使用 let/const)
let studentName = "张三";          // 字符串类型
let studentAge = 20;               // 数字类型
let isPassed = true;               // 布尔类型
let scores = [90, 85, 95];         // 数组类型
let info = {                      // 对象类型
    major: "计算机科学",
    grade: "大三"
};
let emptyValue = null;             // 空类型
let undefinedValue;                // 未定义类型

// 2. 类型检测 (typeof 运算符)
console.log("学生姓名:", studentName, "类型:", typeof studentName);
console.log("年龄:", studentAge, "类型:", typeof studentAge);
console.log("是否通过:", isPassed, "类型:", typeof isPassed);</pre>
        </div>

        <!-- 2. 表达式与运算符 -->
        <h2>2️⃣ 表达式与运算符</h2>
        <div class="code-block">
            <pre>// 1. 算术运算符
let a = 10, b = 3;
let sum = a + b;          // 加法: 13
let difference = a - b;   // 减法: 7
let product = a * b;     // 乘法: 30
let quotient = a / b;     // 除法: 3.333...
let remainder = a % b;    // 取余: 1
let power = a ** 2;      // 幂运算: 100

// 2. 比较运算符
let isGreater = a > b;   // true
let isEqual = a == b;    // false (宽松相等)
let isStrictEqual = a === b; // false (严格相等)

// 3. 逻辑运算符
let hasHighScore = studentAge > 18 && scores[0] > 85; // 逻辑与
let isYoung = studentAge < 20 || studentAge > 25;      // 逻辑或
let notPassed = !isPassed;                            // 逻辑非

console.log("10 + 3 =", sum);
console.log("10 % 3 =", remainder);
console.log("10 > 3?", isGreater);</pre>
        </div>

        <!-- 3. 流程控制 -->
        <h2>3️⃣ 流程控制 (if/else/switch)</h2>
        <div class="code-block">
            <pre>// 1. if/else 条件判断
function judgeScore(score) {
    if (score >= 90) {
        return "优秀 (A)";
    } else if (score >= 80) {
        return "良好 (B)";
    } else if (score >= 70) {
        return "中等 (C)";
    } else if (score >= 60) {
        return "及格 (D)";
    } else {
        return "不及格 (F)";
    }
}

// 2. switch 多分支判断
function getGradeLevel(grade) {
    switch (grade) {
        case "优秀":
            return "排名前10%";
        case "良好":
            return "排名前30%";
        case "中等":
            return "排名前50%";
        case "及格":
            return "排名前70%";
        default:
            return "需努力";
    }
}

// 3. 循环语句 (for/while)
function calculateSum(n) {
    let total = 0;
    for (let i = 1; i <= n; i++) {
        total += i;
    }
    return total;
}

console.log("分数等级:", judgeScore(92));
console.log("1-100累加和:", calculateSum(100));</pre>
        </div>

        <!-- 4. 函数 -->
        <h2>4️⃣ 函数定义与调用</h2>
        <div class="code-block">
            <pre>// 1. 普通函数声明
function add(num1, num2) {
    return num1 + num2;
}

// 2. 函数表达式 (匿名函数)
const multiply = function(num1, num2) {
    return num1 * num2;
};

// 3. 箭头函数 (ES6+)
const divide = (num1, num2) => num1 / num2;

// 4. 带默认参数的函数
function greet(name = "同学") {
    return `Hello, ${name}! 欢迎学习 JavaScript`;
}

// 5. 高阶函数 (接收函数作为参数)
function calculate(num1, num2, operation) {
    return operation(num1, num2);
}

// 调用演示
console.log("加法:", add(5, 3));
console.log("乘法:", multiply(5, 3));
console.log("问候:", greet());
console.log("高阶函数调用:", calculate(10, 2, divide));</pre>
        </div>

        <!-- 运行结果 -->
        <h2>📤 运行结果</h2>
        <div id="output" class="output">
            点击上方按钮运行代码，结果将显示在这里...
        </div>
    </div>

    <script>
        // 获取输出元素
        const outputElement = document.getElementById('output');

        // 重写 console.log 以在页面显示
        const originalLog = console.log;
        console.log = function(...args) {
            originalLog.apply(console, args);
            // 将参数转换为字符串并添加到输出区域
            const message = args.join(' ');
            outputElement.innerHTML += `<div>${message}</div>`;
        };

        // 1. 变量与类型练习
        function variablePractice() {
            let studentName = "张三";
            let studentAge = 20;
            let isPassed = true;
            let scores = [90, 85, 95];
            let info = { major: "计算机科学", grade: "大三" };
            let emptyValue = null;
            let undefinedValue;

            console.log("=== 1. 变量与类型练习 ===");
            console.log("学生姓名:", studentName, "| 类型:", typeof studentName);
            console.log("年龄:", studentAge, "| 类型:", typeof studentAge);
            console.log("是否通过:", isPassed, "| 类型:", typeof isPassed);
            console.log("分数数组:", scores, "| 类型:", typeof scores);
            console.log("个人信息:", info, "| 类型:", typeof info);
            console.log("空值:", emptyValue, "| 类型:", typeof emptyValue);
            console.log("未定义:", undefinedValue, "| 类型:", typeof undefinedValue);
            console.log("------------------------");
        }

        // 2. 表达式练习
        function expressionPractice() {
            let a = 10, b = 3;
            let sum = a + b;
            let difference = a - b;
            let product = a * b;
            let quotient = a / b;
            let remainder = a % b;
            let power = a ** 2;
            let isGreater = a > b;
            let isEqual = a == b;
            let isStrictEqual = a === b;
            let hasHighScore = studentAge > 18 && scores[0] > 85;
            let isYoung = studentAge < 20 || studentAge > 25;
            let notPassed = !isPassed;

            console.log("=== 2. 表达式练习 ===");
            console.log("10 + 3 =", sum);
            console.log("10 - 3 =", difference);
            console.log("10 * 3 =", product);
            console.log("10 / 3 =", quotient.toFixed(3));
            console.log("10 % 3 =", remainder);
            console.log("10² =", power);
            console.log("10 > 3?", isGreater);
            console.log("10 == 3?", isEqual);
            console.log("10 === 3?", isStrictEqual);
            console.log("年龄>18且分数>85?", hasHighScore);
            console.log("------------------------");
        }

        // 3. 流程控制练习
        function controlFlowPractice() {
            function judgeScore(score) {
                if (score >= 90) return "优秀 (A)";
                if (score >= 80) return "良好 (B)";
                if (score >= 70) return "中等 (C)";
                if (score >= 60) return "及格 (D)";
                return "不及格 (F)";
            }

            function getGradeLevel(grade) {
                switch (grade) {
                    case "优秀 (A)": return "排名前10%";
                    case "良好 (B)": return "排名前30%";
                    case "中等 (C)": return "排名前50%";
                    case "及格 (D)": return "排名前70%";
                    default: return "需努力";
                }
            }

            function calculateSum(n) {
                let total = 0;
                for (let i = 1; i <= n; i++) total += i;
                return total;
            }

            let testScore = 88;
            let scoreLevel = judgeScore(testScore);
            let gradeDesc = getGradeLevel(scoreLevel);
            let sum100 = calculateSum(100);

            console.log("=== 3. 流程控制练习 ===");
            console.log("测试分数:", testScore, "| 等级:", scoreLevel);
            console.log("等级描述:", gradeDesc);
            console.log("1-100累加和:", sum100);
            console.log("------------------------");
        }

        // 4. 函数练习
        function functionPractice() {
            function add(num1, num2) { return num1 + num2; }
            const multiply = function(num1, num2) { return num1 * num2; };
            const divide = (num1, num2) => num1 / num2;
            function greet(name = "同学") { return `Hello, ${name}!`; }
            function calculate(num1, num2, operation) { return operation(num1, num2); }

            console.log("=== 4. 函数练习 ===");
            console.log("add(5, 3) =", add(5, 3));
            console.log("multiply(5, 3) =", multiply(5, 3));
            console.log("divide(10, 2) =", divide(10, 2));
            console.log("greet() =", greet());
            console.log("greet('李四') =", greet('李四'));
            console.log("calculate(10, 5, add) =", calculate(10, 5, add));
            console.log("------------------------");
        }

        // 运行所有练习
        function runAll() {
            clearOutput();
            variablePractice();
            expressionPractice();
            controlFlowPractice();
            functionPractice();
        }

        // 清空输出
        function clearOutput() {
            outputElement.innerHTML = "结果已清空，点击运行按钮重新执行...";
        }

        // 全局暴露函数
        window.runAll = runAll;
        window.clearOutput = clearOutput;
    </script>
</body>
</html>
