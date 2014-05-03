在```src/common/fqterm_config.cpp```里有关于FQTerm配置文件的实现。
FQTerm配置文件被读取后，存储在一个QMap对象中，由sectionName和itemName获取配置项。

1. bool FQTermConfig::loadFromStream(QTextStream &is)      
从文本流中获取配置文件内容
2. QString FQTermConfig::getItemValue(const QString &szSection, const QString &szItemName) const      
获取配置项
