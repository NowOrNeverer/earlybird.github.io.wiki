# 欢迎大家来到早起鸟的Wiki
### 无论你是狮子还是羚羊，当太阳升起时，你最好开始奔跑！
`private void removeDuplicateWithOrder(List list) {
        Set set = new HashSet();
        List newList = new ArrayList();
        for (Iterator iter = list.iterator(); iter.hasNext();) {
            Object element = iter.next();
            if (set.add(element)){
                newList.add(element);
            }
        }
        list.clear();
        list.addAll(newList);
    }`

