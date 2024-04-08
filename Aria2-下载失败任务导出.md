
```
const isNull = (obj) => typeof obj === 'undefined' || obj === null;
const isObject = (obj) => !isNull(obj) && typeof obj === 'object' && !Array.isArray(obj);
const isString = (obj) => !isNull(obj) && typeof obj === 'string';
const isNumber = (obj) => !isNull(obj) && typeof obj === 'number';
const isElement = (obj) => !isNull(obj) && obj instanceof Element;
const isNode = (obj) => !isNull(obj) && obj instanceof Node;
const isDate = (obj) => !isNull(obj) && obj instanceof Date;
const isStringTupleArray = (obj) => Array.isArray(obj) && obj.every(item => Array.isArray(item) && item.length === 2 && typeof item[0] === 'string' && typeof item[1] === 'string');
const hasFunction = (obj, method) => {
    return !method.isEmpty() && !isNull(obj) ? method in obj && typeof obj[method] === 'function' : false;
};
const getString = (obj) => {
    obj = obj instanceof Error ? String(obj) : obj;
    obj = obj instanceof Date ? obj.format('YYYY-MM-DD') : obj;
    return typeof obj === 'object' ? JSON.stringify(obj, null, 2) : String(obj);
};
Array.prototype.any = function () {
    return this.prune().length > 0;
};
Array.prototype.prune = function () {
    return this.filter(i => i !== null && typeof i !== 'undefined');
};
Array.prototype.unique = function (prop) {
    return this.filter((item, index, self) => index === self.findIndex((t) => (prop ? t[prop] === item[prop] : t === item)));
};
Array.prototype.union = function (that, prop) {
    return [...this, ...that].unique(prop);
};
Array.prototype.intersect = function (that, prop) {
    return this.filter((item) => that.some((t) => prop ? t[prop] === item[prop] : t === item)).unique(prop);
};
Array.prototype.difference = function (that, prop) {
    return this.filter((item) => !that.some((t) => prop ? t[prop] === item[prop] : t === item)).unique(prop);
};
Array.prototype.complement = function (that, prop) {
    return this.union(that, prop).difference(this.intersect(that, prop), prop);
};
Array.prototype.complement = function (that, prop) {
    const intersect = this.intersect(that, prop);
    return this.union(that, prop).difference(intersect, prop);
};
String.prototype.isEmpty = function () {
    return !isNull(this) && this.length === 0;
};
String.prototype.among = function (start, end) {
    if (this.isEmpty() || start.isEmpty() || end.isEmpty()) {
        throw new Error('Empty');
    }
    let body = !this.split(start).pop().isEmpty() ? this.split(start).pop() : '';
    return !body.split(end).shift().isEmpty() ? body.split(end).shift() : '';
};
String.prototype.splitLimit = function (separator, limit) {
    if (this.isEmpty() || isNull(separator)) {
        throw new Error('Empty');
    }
    let body = this.split(separator);
    return limit ? body.slice(0, limit).concat(body.slice(limit).join(separator)) : body;
};
String.prototype.truncate = function (maxLength) {
    return this.length > maxLength ? this.substring(0, maxLength) : this.toString();
};
String.prototype.trimHead = function (prefix) {
    return this.startsWith(prefix) ? this.slice(prefix.length) : this.toString();
};
String.prototype.trimTail = function (suffix) {
    return this.endsWith(suffix) ? this.slice(0, -suffix.length) : this.toString();
};
String.prototype.toURL = function () {
    let URLString = this;
    if (URLString.split('//')[0].isEmpty()) {
        URLString = `${originalWindow.location.protocol}${URLString}`;
    }
    return new URL(URLString.toString());
};
Array.prototype.append = function (arr) {
    this.push(...arr);
};
function UUID() {
    return Array.from({ length: 8 }, () => (((1 + Math.random()) * 0x10000) | 0).toString(16).substring(1)).join('')
}
function prune(obj) {
    if (Array.isArray(obj)) {
        return obj.filter(isNotEmpty).map(prune);
    }
    if (isElement(obj) || isNode(obj)) {
        return obj;
    }
    if (isObject(obj)) {
        return Object.fromEntries(Object.entries(obj)
            .filter(([key, value]) => isNotEmpty(value))
            .map(([key, value]) => [key, prune(value)]));
    }
    return isNotEmpty(obj) ? obj : undefined;
}
function isNotEmpty(obj) {
    if (isNull(obj)) {
        return false;
    }
    if (Array.isArray(obj)) {
        return obj.some(isNotEmpty);
    }
    if (isString(obj)) {
        return !obj.isEmpty();
    }
    if (isNumber(obj)) {
        return !Number.isNaN(obj);
    }
    if (isElement(obj) || isNode(obj)) {
        return true;
    }
    if (isObject(obj)) {
        return Object.values(obj).some(isNotEmpty);
    }
    return true;
}
function analyzeLocalPath(path) {
    let matchPath = path.replaceAll('//', '/').replaceAll('\\\\', '/').match(/^([a-zA-Z]:)?[\/\\]?([^\/\\]+[\/\\])*([^\/\\]+\.\w+)$/);
    if (isNull(matchPath))
        throw new Error(`Path Error ["${path}"]`);
    try {
        return {
            fullPath: matchPath[0],
            drive: matchPath[1] || '',
            filename: matchPath[3]
        };
    }
    catch (error) {
        throw new Error(`Path Error ["${matchPath.join(',')}"]`);
    }
}
var config = {
    aria2Path: '',//you aria2 rpc url
    aria2Token: ''//you aria2 token
}
async function aria2API(method, params) {
    return await (await fetch(config.aria2Path, {
        headers: {
            'accept': 'application/json',
            'content-type': 'application/json'
        },
        body: JSON.stringify({
            jsonrpc: '2.0',
            method: method,
            id: UUID(),
            params: [`token:${config.aria2Token}`, ...params]
        }),
        method: 'POST'
    })).json();
}
let allStopped = (await aria2API('aria2.tellStopped', [
    0, 2048,
    [
        "gid",
        "files",
        "dir",
        "totalLength",
        "completedLength",
        "status",
        "errorCode",
        'bittorrent'
    ]
])).result;
let completed = prune(allStopped.filter(task => isNull(task.bittorrent) && (task.status === 'complete' || task.errorCode === '13')).map((task) => {
    let Path = analyzeLocalPath(task.files[0].path);
    let ID = Path.filename?.match(/\[([^\[\]]*)\](?=[^\[]*$)/g)?.pop().substr(1).slice(0, -1) ?? '';
    return {
        key: ID.toLowerCase(),
        id: ID,
        path: Path
    };
})).unique('key');
let closed = prune(allStopped.filter(task => task.status === "removed").map(task=> {
    let Path = analyzeLocalPath(task.files[0].path);
    let ID = Path.filename?.match(/\[([^\[\]]*)\](?=[^\[]*$)/g)?.pop().substr(1).slice(0, -1) ?? '';
    return {
        key: ID.toLowerCase(),
        id: ID,
        path: Path
    };
})).unique('key');
console.log(JSON.stringify(closed.difference(completed,'key').map(task => {
    let name = task.path.filename?.trimTail(`[${task.id}].mp4`);
    return {
        key: task.id,
        value: {
            Title: name
        }
    };
})));
```