# Lucene结构

![image.png](https://upload-images.jianshu.io/upload_images/13585252-be04d7f36240a34f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 组件

## 索引组件

如何在诸多文件中找出包含某个词或某个短语的文件？

最初级的方法是，顺序扫描每个文件，问题是文件越大，性能越差。
还有一种做法是，建立文本索引，将文本内容转换成能够快速搜索的格式。

建立索引的步骤
1. 获取内容（使用爬虫）
2. 建立文档（提取有效、格式化的内容）
3. 文档分析（分词）
4. 文档索引

## 搜索组件

搜索质量如何衡量？

由查准率和查全率来衡量。
查全率用来衡量搜索系统查找相关文档的能力。（某名字对应10条记录，能否都找到）
查准率用来衡量搜索系统过滤非相关文档的能力。（搜索某名字，是否会出现其他名字的记录）

搜索的步骤
1. 建立查询
2. 搜索查询
3. 展现结果

搜索理论模型
- 纯布尔模型 （匹配文档与评分不相关）
- 向量空间模型（语句与文档之间计算相关性）
- 概率模型

# 程序示例

## 建立索引

```java

import org.apache.lucene.analysis.Analyzer;
import org.apache.lucene.index.IndexWriter;
import org.apache.lucene.analysis.standard.StandardAnalyzer;
import org.apache.lucene.document.Document;
import org.apache.lucene.document.Field;
import org.apache.lucene.index.IndexWriterConfig;
import org.apache.lucene.store.FSDirectory;
import org.apache.lucene.store.Directory;

import java.io.File;
import java.io.FileFilter;
import java.io.IOException;
import java.io.FileReader;
import java.nio.file.Paths;

public class IndexTest {

    //索引写入对象
    private IndexWriter writer;


    public static void main(String[] args) throws Exception {

        String rootPath = "/searchengine/surfbird-search";
        String indexDir = rootPath + "/index";         //1 指定目录创建索引
        String dataDir = rootPath + "/data";          //2 对指定目录中的*.txt文件进行索引

        long start = System.currentTimeMillis();
        IndexTest indexer = new IndexTest(indexDir);
        int numIndexed;
        try {
            numIndexed = indexer.index(dataDir, new TextFilesFilter());
        } finally {
            indexer.close();
        }
        long end = System.currentTimeMillis();

        System.out.println("Indexing " + numIndexed + " files took "
                + (end - start) + " milliseconds");
    }

    

    public IndexTest(String indexDir) throws IOException {
        //FS file system文件系统，指定文档索引存储目录
        Directory dir = FSDirectory.open(Paths.get(indexDir));
        //标准分词器，会自动去掉空格啊，is a the等单词,如果是中文，会单字分词
        Analyzer analyzer = new StandardAnalyzer();
        //将标准分词器配到写索引的配置中
        IndexWriterConfig config = new IndexWriterConfig(analyzer); 
        //实例化索引写入对象，
        writer = new IndexWriter(dir, config); 
    }

    public void close() throws IOException {
        writer.close();                             //4 关闭IndexWriter
    }

    public int index(String dataDir, FileFilter filter)
            throws Exception {

        File[] files = new File(dataDir).listFiles();

        for (File f : files) {
            if (!f.isDirectory() &&
                    !f.isHidden() &&
                    f.exists() &&
                    f.canRead() &&
                    (filter == null || filter.accept(f))) {
                indexFile(f);
            }
        }

        return writer.numDocs();                     //5 返回被索引的文档数
    }

    private static class TextFilesFilter implements FileFilter {
        public boolean accept(File path) {
            return path.getName().toLowerCase()        //6 只索引*.txt文件，采用FileFilter
                    .endsWith(".txt");                  //6
        }
    }

    protected Document getDocument(File f) throws Exception {
        //文档对象
        Document doc = new Document();
        //向文档中添加域（域名，域值）
        doc.add(new Field("contents", new FileReader(f)));      //7 索引文件内容
        doc.add(new Field("filename", f.getName(),              //8 索引文件名
                Field.Store.YES, Field.Index.NOT_ANALYZED));//8
        //Store是否存储
        doc.add(new Field("fullpath", f.getCanonicalPath(),     //9 索引文件完整路径
                Field.Store.YES, Field.Index.NOT_ANALYZED));//9
        return doc;
    }

    private void indexFile(File f) throws Exception {
        System.out.println("Indexing " + f.getCanonicalPath());
        Document doc = getDocument(f);
        writer.addDocument(doc);                              //10 向Lucene索引中添加文档
    }
}

```

## 搜索索引

```java

import org.apache.lucene.analysis.Analyzer;
import org.apache.lucene.document.Document;
import org.apache.lucene.index.DirectoryReader;
import org.apache.lucene.index.IndexReader;
import org.apache.lucene.queryparser.classic.ParseException;
import org.apache.lucene.queryparser.classic.QueryParser;
import org.apache.lucene.search.IndexSearcher;
import org.apache.lucene.search.Query;
import org.apache.lucene.search.ScoreDoc;
import org.apache.lucene.search.TopDocs;
import org.apache.lucene.store.FSDirectory;
import org.apache.lucene.store.Directory;
import org.apache.lucene.analysis.standard.StandardAnalyzer;
import java.io.IOException;
import java.nio.file.Paths;

public class SearchTest {

    public static void search(String indexDir, String q)
            throws IOException, ParseException {

        Directory dir = FSDirectory.open(Paths.get(indexDir));
        IndexReader reader = DirectoryReader.open(dir);
        Analyzer analyzer = new StandardAnalyzer(); //标准分词器，会自动去掉空格啊，is a the等单词
        QueryParser parser = new QueryParser("contents", analyzer); //查询解析器
        Query query = parser.parse(q);              //4
        long start = System.currentTimeMillis();

        IndexSearcher searcher = new IndexSearcher(reader);
        TopDocs hits = searcher.search(query, 10); //5 搜索索引
        long end = System.currentTimeMillis();

        System.err.println("Found " + hits.totalHits +   //6 记录索引状态
                " document(s) (in " + (end - start) +        // 6
                " milliseconds) that matched query '" +     // 6
                q + "':");                                   // 6

        for (ScoreDoc scoreDoc : hits.scoreDocs) {
            Document doc = searcher.doc(scoreDoc.doc);               //7 返回匹配文本
            System.out.println(doc.get("fullpath"));  //8 显示匹配文件名
        }

        reader.close();                                //9 关闭IndexSearcher
    }

    public static void main(String[] args) {
        String rootPath = "/searchengine/surfbird-search";
        String indexDir = rootPath + "/index";         //1 指定目录创建索引
        String q = "周瑜"; //查询这个字符串
        try {
            search(indexDir, q);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

}

```

## 索引核心类

- IndexWriter
- Directory
- Analyzer
- Document
- Field

IndexWriter
负责创建新索引，或打开已有索引。

Directory
描述索引存放位置

Analyzer
从被索引文本文件中提取语汇单元，并剔除无用信息。

## 搜索核心类

- IndexSearcher
- Term
- Query
- TermQuery
- TopDocs


