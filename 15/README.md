# 实验15：树图与漏斗图

| 文件 | 说明 |
| --- | --- |
| `1.html` | 公司组织结构树图（tree） |
| `2.html` | 购物流程转化率漏斗图（funnel） |
| `screenshots/` | 两个图的效果截图 |

---

## 一、公司组织结构树图

用 `type: 'tree'` 画树图，数据通过 `children` 嵌套表示层级：总经理 → 三位总监 → 各部门。节点用矩形，文字放在节点内部。

```javascript
var chart = echarts.init(document.getElementById('main'));

chart.setOption({
    title: { text: '公司组织结构', left: 'center' },
    series: [{
        type: 'tree',
        data: [{
            name: '总经理',
            itemStyle: { color: '#5DBB83' },
            children: [
                {
                    name: '职能总监',
                    itemStyle: { color: '#5DBB83' },
                    children: [
                        { name: '人力资源部', itemStyle: { color: '#F2A05A' } },
                        { name: '行政部', itemStyle: { color: '#F2A05A' } },
                        { name: '财务部', itemStyle: { color: '#F2A05A' } }
                    ]
                },
                {
                    name: '服务总监',
                    itemStyle: { color: '#5DBB83' },
                    children: [
                        { name: '技术部', itemStyle: { color: '#F2A05A' } },
                        { name: '销售部', itemStyle: { color: '#F2A05A' } },
                        { name: '客服部', itemStyle: { color: '#F2A05A' } }
                    ]
                },
                {
                    name: '市场总监',
                    itemStyle: { color: '#5DBB83' },
                    children: [
                        { name: '企划部', itemStyle: { color: '#F2A05A' } },
                        { name: '推广部', itemStyle: { color: '#F2A05A' } },
                        { name: '广告部', itemStyle: { color: '#F2A05A' } }
                    ]
                }
            ]
        }],
        orient: 'LR',              // 从左到右展开
        symbol: 'rect',            // 节点形状为矩形
        symbolSize: [100, 38],     // 节点宽高
        edgeShape: 'curve',        // 连线为曲线
        expandAndCollapse: false,  // 不允许点击展开/收起
        label: {
            position: 'inside',
            color: '#fff',
            fontSize: 14
        },
        leaves: {
            label: { position: 'inside', color: '#fff' }
        },
        lineStyle: { color: '#ccc', width: 2 },
        top: '10%',
        left: '5%',
        right: '15%',
        bottom: '10%'
    }]
});
```

完整代码见 [1.html](1.html)。

![公司组织结构树图](screenshots/1-tree.png)

---

## 二、购物流程转化率漏斗图

用 `type: 'funnel'` 画漏斗图，五个环节按数值从大到小排列，右侧标签显示预期转化率，中间用 `graphic` 叠加实际转化率文字。

```javascript
var chart = echarts.init(document.getElementById('main'));

chart.setOption({
    title: {
        text: '购物流程中各个环节的预期与实际转化率',
        left: 'center'
    },
    legend: {
        bottom: 10,
        data: ['浏览网站', '放入购物车', '生成订单', '支付订单', '完成交易']
    },
    series: [{
        type: 'funnel',
        left: '10%',
        width: '55%',
        top: '14%',
        bottom: '18%',
        min: 0,
        max: 100,
        minSize: '0%',
        maxSize: '100%',
        sort: 'descending',   // 从大到小排列
        gap: 2,               // 每层之间的间距
        label: {
            show: true,
            position: 'right',
            formatter: function(p) {
                return '预期' + p.name + ': ' + p.value + '%';
            }
        },
        labelLine: { show: true },
        itemStyle: { borderColor: '#fff', borderWidth: 2 },
        data: [
            { value: 100, name: '浏览网站', itemStyle: { color: '#798BC9' } },
            { value: 88, name: '放入购物车', itemStyle: { color: '#A9D48E' } },
            { value: 60, name: '生成订单', itemStyle: { color: '#F4D68D' } },
            { value: 40, name: '支付订单', itemStyle: { color: '#E58D8D' } },
            { value: 25, name: '完成交易', itemStyle: { color: '#8CC7D9' } }
        ]
    }],
    // 用 graphic 文本在漏斗中间标出实际转化率
    graphic: {
        elements: [
            { type: 'text', left: '36%', top: '21%', style: { text: '80%', fill: '#fff', fontSize: 18 } },
            { type: 'text', left: '36%', top: '34%', style: { text: '50%', fill: '#fff', fontSize: 18 } },
            { type: 'text', left: '36%', top: '48%', style: { text: '30%', fill: '#fff', fontSize: 18 } },
            { type: 'text', left: '36%', top: '62%', style: { text: '10%', fill: '#fff', fontSize: 18 } },
            { type: 'text', left: '36%', top: '75%', style: { text: '5%', fill: '#fff', fontSize: 18 } }
        ]
    }
});
```

完整代码见 [2.html](2.html)。

![购物流程漏斗图](screenshots/2-funnel.png)

---

## 三、笔记整理

### 3.1 树图的相关设置

`type: 'tree'` 表示树图，数据用 `children` 数组一层层嵌套。常用属性（超过三个，任选 3 个）：

- `orient`：展开方向，`'LR'` 从左到右，`'TB'` 从上到下。
- `symbol` / `symbolSize`：节点形状和大小，如 `'rect'`、`[100, 38]`。
- `expandAndCollapse`：是否允许点击节点展开 / 收起。

```javascript
series: [{
    type: 'tree',
    orient: 'LR',
    symbol: 'rect',
    symbolSize: [100, 38],
    expandAndCollapse: false,
    data: [{ name: '总经理', children: [{ name: '职能总监' }] }]
}]
```

### 3.2 漏斗图的相关设置

`type: 'funnel'` 表示漏斗图。常用属性（任选 3 个）：

- `sort`：排序方式，`'descending'` 从大到小（漏斗形），`'ascending'` 从小到大（金字塔形）。
- `gap`：各层之间的间距。
- `minSize` / `maxSize`：最小值、最大值对应的宽度百分比。

```javascript
series: [{
    type: 'funnel',
    sort: 'descending',
    gap: 2,
    minSize: '0%',
    maxSize: '100%',
    data: [{ value: 100, name: '浏览网站' }, { value: 25, name: '完成交易' }]
}]
```

### 3.3 标签与辅助文字

- `label.position`：树图用 `'inside'` 把文字放进节点；漏斗图用 `'right'` 放到右侧，并配合 `labelLine` 显示引导线。
- `label.formatter`：用函数自定义标签内容，如 `'预期' + p.name + ': ' + p.value + '%'`。
- `graphic.elements`：在图表任意位置叠加文字、图形，本实验用它标出实际转化率。

### 3.4 遇到的问题

1. 页面空白、控制台报 `echarts is not defined`：没有引入 ECharts 库，需要在 `<script>` 前加 `<script src="https://cdn.jsdelivr.net/npm/echarts@5.5.0/dist/echarts.min.js"></script>`，且要联网。
2. 文件扩展名写成 `.thml` 导致浏览器不识别：改成 `.html` 即可。
