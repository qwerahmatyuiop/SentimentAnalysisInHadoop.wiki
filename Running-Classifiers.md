Running Naive Bayes / Dictionary Based 
1.      Run start-all.sh 
2.      make directories(hadoop fs -mkdir path) /user/ubuntu/dictionary /user/ubuntu/dataset /user/ubuntu/Final/Final 
3.      put into hdfs(hadoop fs -put file) 
        1.      hadoop fs -put negative-words-combined.text /user/ubuntu/dictionary/ 
        2.      hadoop fs -put positive-words-combined.text /user/ubuntu/dictionary/ 
        3.      hadoop fs -put stop-words.text /user/ubuntu/dictionary/ 
        4.      hadoop fs -put positive-text negative-text /user/ubuntu/dataset 
        5.      hadoop fs -put finalData /user/ubuntu/Final/Final 
4.      run ./compileandrun.sh from either bayes(Naive Bayes) or wordcountprof(Dictionary Based) folder 
5.      results will be in hdfs /user/ubuntu/output/ for Dictionary Based and /user/ubuntu/output2/ for Naive Bayes
6.      to view results: hadoop fs -cat /user/ubuntu/output/* for Dictionary Based and hadoop fs -cat /user/ubuntu/output/2 for Naive Bayes
