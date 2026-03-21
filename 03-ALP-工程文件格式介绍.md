AMLL Editor 的工程文件格式扩展名为 `.alp`，是新建文件时的默认格式。ALP 是 **A**MLL Editor **L**yric **P**roject 的缩写。

## 为什么要有 ALP 格式

此前我们使用 TTML 作为交换与存储的首要格式。TTML 是 W3C 制定的一种基于 XML 的逐字歌词格式。使用 TTML 的过程中我们注意到了一些问题：

- 基于 XML 的格式对序列化和反序列化造成了诸多不便。而且不同软件对 TTML 进行了不同扩展。例如 AMLL 生态自身就有一些私有属性，Apple Music 也加入了一些私有属性和标签，等等。不同软件对于相同信息的保存位置不同，为了适配这些情况，TTML 解析器的逻辑变得越来越复杂。
- 编辑与分发歌词的需求是矛盾的：歌词的编辑需要与音频绑定，需要大量中间信息（占位拍、书签等），需要编辑器自主可控。歌词的分发需要减小体积、移除中间信息、尽可能适配多的应用，且音频分发由流媒体平台完成。两个场景下的需求存在相当大的矛盾。

因此我们认为有必要建立一种新的文件格式规范，专门用于编辑逐字歌词。它具有如下特性：

- 携带对应的音频文件
- 基于 JSON
- 自主可控
- 便于扩展

因此我们设计了 ALP 工程文件。它符合了上面的全部需求。

## ALP 格式标准

**如果你只是用户而不是开发者，可以略过这一部分。**

ALP 文件的本质是一个 ZIP 压缩包。将扩展名改为 `.zip` 即可解压。这里仍然以 [`EXAMPLE-OnTheJourney.alp`](./assets/EXAMPLE-OnTheJourney.alp) 为例，解压后内容物如下：

```
.
├── manifest.json
├── data.json
└── 魏晨,Nea,HOYO-MiX - 不虚此行 On the Journey.mp3
```

`manifest.json` 描述了文件的元数据，`data.json` 是歌词数据文件（该文件名由元数据定义）。`.mp3` 音频文件便是所对应的歌曲音频文件。

目前元数据 `manifest.json` 最新版本为 `ALPv0.0`，接口描述如下（你可以在 [源码](https://github.com/amll-dev/amll-editor/tree/main/src/core/file/project/fileVer) 中找到接口定义文件）：

```ts
export interface ProjManifest_0_0 {
  /** 文件版本 (用于验证文件有效性) */
  fileVersion: "ALPv0.0";

  /** 制作软件 */
  createdBy: string;
  /** 编辑器版本 (制作软件自行决定，不用于验证文件有效性) */
  editorVersion: string;

  /** 文件创建时间，UTC 字符串 */
  createdAt: string;
  /** 文件最后编辑时间，UTC 字符串 */
  modifiedAt: string;

  /** 数据文件版本 */
  dataVersion: "ALDv0.0" | "ALDv0.1";
  /** 数据文件名称 */
  dataFilename: string;

  /** 嵌入的音频文件名，可选 */
  mediaFilename?: string;
}
```

其中的 `mediaFilename` 是可选的。如果没有嵌入音频文件，则该属性不存在。

例如这个示例工程的 `manifest.json` 内容如下：

```json
{
  "createdBy": "AMLL Editor BETA",
  "editorVersion": "0.0.0",
  "fileVersion": "ALPv0.0",
  "createdAt": "2026-03-12T02:55:12.475Z",
  "modifiedAt": "2026-03-12T02:55:12.475Z",
  "dataVersion": "ALDv0.1",
  "dataFilename": "data.json",
  "mediaFilename": "魏晨,Nea,HOYO-MiX - 不虚此行 On the Journey.mp3"
}
```

`dataFilename` 属性对应 JSON 格式的数据文件。目前最新版本为 `ALDv0.1`。接口描述如下（你可以在 [源码](https://github.com/amll-dev/amll-editor/tree/main/src/core/file/project/dataVer) 中找到接口定义文件）：

```ts
export interface ProjData_0_1 {
  /** 歌词数据文件版本 */
  dataVersion: "ALDv0.1";

  /** 歌词元数据，一个键对应多个值 */
  metadata: Record<string, string[]>;
  /** 歌词行 */
  lines: {
    /** 全局唯一 id */
    id: string;
    /** 行翻译 */
    translation: string;
    /** 行音译 */
    romanization: string;
    /** 是否为背景歌词 */
    background: boolean;
    /** 是否为对唱歌词 */
    duet: boolean;
    /** 起始时间，毫秒 */
    startTime: number;
    /** 结束时间，毫秒 */
    endTime: number;
    /** 行中的音节 */
    syllables: {
      /** 全局唯一 id */
      id: string;
      /** 起始时间，毫秒 */
      startTime: number;
      /** 结束时间，毫秒 */
      endTime: number;
      /** 音节文本内容 */
      text: string;
      /** 音节音译（逐字音译） */
      romanization: string;
      /** 占位拍，整数 */
      placeholdingBeat: number;
      /** 是否加书签 */
      bookmarked: boolean;
    }[];
    /** 是否在时轴页忽略 */
    ignoreInTiming: boolean;
    /** 是否加书签 */
    bookmarked: boolean;
    /** 是否强制将结束时间绑定到下行起始 */
    connectNext?: boolean;
  }[];
}
```
