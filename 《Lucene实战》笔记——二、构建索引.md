
顺序搜索与倒排索引的优缺点

# 索引过程

![image.png](https://upload-images.jianshu.io/upload_images/13585252-ab5c433a895aa8ed.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 查看索引

使用Luke，Luke的版本要和Lucene的版本保持一致。否则，打不开。例如我的Lucene版本为5.3.0，则我要找支持5.3.0的Luke。

![image.png](https://upload-images.jianshu.io/upload_images/13585252-e90c7485af250a7a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![image.png](https://upload-images.jianshu.io/upload_images/13585252-e5c83bd57390f1cd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 域

```java

public class FieldType implements IndexableFieldType {

  /** Data type of the numeric value
   * @since 3.2
   */
  public enum NumericType {
    /** 32-bit integer numeric type */
    INT, 
    /** 64-bit long numeric type */
    LONG, 
    /** 32-bit float numeric type */
    FLOAT, 
    /** 64-bit double numeric type */
    DOUBLE
  }

  private boolean stored;
  private boolean tokenized = true;
  private boolean storeTermVectors;
  private boolean storeTermVectorOffsets;
  private boolean storeTermVectorPositions;
  private boolean storeTermVectorPayloads;
  private boolean omitNorms;
  private IndexOptions indexOptions = IndexOptions.NONE;
  private NumericType numericType;
  private boolean frozen;
  private int numericPrecisionStep = NumericUtils.PRECISION_STEP_DEFAULT;
  private DocValuesType docValuesType = DocValuesType.NONE;

  /**
   * Create a new mutable FieldType with all of the properties from <code>ref</code>
   */
  public FieldType(FieldType ref) {
    //是否存储，存储会开销磁盘空间，但查询速度快。
    this.stored = ref.stored();
    //是否分词，分词是为了索引，索引是为了搜索。
    //需要分词的，标题，内容
    //通常不需要分词的，例如ID不需要分词，身份证号码，手机号码
    this.tokenized = ref.tokenized();
    this.storeTermVectors = ref.storeTermVectors();
    this.storeTermVectorOffsets = ref.storeTermVectorOffsets();
    this.storeTermVectorPositions = ref.storeTermVectorPositions();
    this.storeTermVectorPayloads = ref.storeTermVectorPayloads();
    this.omitNorms = ref.omitNorms();
    //是否需要索引
    //需要索引：文件标题，文章内容，ID，身份证号码
    //不需要索引：文件地址
    this.indexOptions = ref.indexOptions();
    this.numericType = ref.numericType();
    this.numericPrecisionStep = ref.numericPrecisionStep();
    this.docValuesType = ref.docValuesType();
    // Do not copy frozen!
  }
  
  /**
   * Create a new FieldType with default properties.
   */
  public FieldType() {
  }


```

索引域的类型
```java
public final class FloatField extends Field {}

//分析，索引
public final class TextField extends Field {}

//Long类型，分析，索引，例如价格区间查找
public final class LongField extends Field {}

public final class IntField extends Field {}

public final class DoubleField extends Field {}

不索引，不分析，但存储。用于重载，支持多种类型。
public final class StoredField extends Field {}

//字符串类型，索引，不分析
public final class StringField extends Field {}

```