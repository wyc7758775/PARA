# 手写deepClone

```js
function deepClone(target, map = new WeakMap()) {
    // 1. 处理基本数据类型和null
    if (target === null || typeof target !== 'object') {
        return target;
    }

    // 2. 处理循环引用
    if (map.has(target)) {
        return map.get(target);
    }

    // 3. 处理特殊对象类型
    if (target instanceof Date) {
        return new Date(target.getTime());
    }

    if (target instanceof RegExp) {
        return new RegExp(target.source, target.flags);
    }

    if (target instanceof Map) {
        const cloneMap = new Map();
        map.set(target, cloneMap);
        target.forEach((value, key) => {
            cloneMap.set(deepClone(key, map), deepClone(value, map));
        });
        return cloneMap;
    }

    if (target instanceof Set) {
        const cloneSet = new Set();
        map.set(target, cloneSet);
        target.forEach(value => {
            cloneSet.add(deepClone(value, map));
        });
        return cloneSet;
    }

    // 4. 处理数组和普通对象
    
    const cloneObj = Array.isArray(target) ? [] : Object.create(Object.getPrototypeOf(target));
    map.set(target, cloneObj);

    // 5. 复制Symbol类型的属性键
    const symbolKeys = Object.getOwnPropertySymbols(target);
    for (const symKey of symbolKeys) {
        cloneObj[symKey] = deepClone(target[symKey], map);
    }

    // 6. 复制所有可枚举属性（包括字符串键）
    for (const key in target) {
        if (target.hasOwnProperty(key)) {
            cloneObj[key] = deepClone(target[key], map);
        }
    }

    return cloneObj;
}
```