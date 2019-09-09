URL

`http://localhost:8081/cataloguing/importCatalogue/v1/parse`

METHOD

`GET`


HEADER

```
libCode:lib1
patronId:DTE6DAY1
token:eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJCaGVhdmVyIEluYyIsImF1ZCI6Ik5HTDQgQXBwIiwiaWF0IjoxNTY3OTgyNTgwMDQ0LCJleHAiOjE1Njc5ODQzODAwNDQsInBhdHJvbklkIjoiRFRFNkRBWTEiLCJsaWJDb2RlIjoibGliMSJ9.uoToFF0Fujcjk_XIygs9cmfiFGEjTBnB5jmfhbztLx4
requestId: 488b23b1-a842-4425-a46a-6c4cd59cc7dd
Content-Type:application/json
```

REQUEST PARAMS

```
isoRecord:02209cam a2200373 i 45000010009000000050017000090080041000269060045000679250042001129550134001540100017002880200030003050200030003350200026003650400028003910420008004190500021004270820012004482450070004602460049005302640045005793000045006243360026006693370028006953380027007234900025007505040061007755050634008365210019014706500062014897000031015517760135015829630118017171949184920180102102846.0170213s2018    mnua     b    001 0 eng    a7bcbccorignewd1eecipf20gy-gencatlg0 aacquireb1 shelf copyxpolicy default  bxk16 2017-02-13ixk16 2017-02-13wxk16 2017-02-13axn11 2017-11-30 1 copy rec'd., to CIP ver.fxk25 2017-01-02 (telework) to CALM  a  2016047450  a9781632354143 (hardcover)  a9781632354853 (softcover)  z9781621435372 (ebook)  aDLCbengcDLCerdadDLC  apcc00aPS662b.A13 201800a81522304aThe 12 most influential speeches of all time /cby Marne Ventura.3 aTwelve most influential speeches of all time 1aMankato, MN :b12 Story Library,c[2018]  a32 pages :bcolor illustrations ;c24 cm  atextbtxt2rdacontent  aunmediatedbn2rdamedia  avolumebnc2rdacarrier0 aThe most influential  aIncludes bibliographical references (page 31) and index.0 aSpeech to the troops at Tilbury / by Elizabeth I -- Give me liberty or give me death / by Patrick Henry -- Ain't I a woman? / by Sojourner Truth -- What to the slave is the Fourth of July / by Frederick Douglass -- The Gettysburg Address / by Abraham Lincoln -- Women's rights to the suffrage / by Susan B. Anthony -- Surrender speech / by Chief Joseph -- Do or die / by Mahatma Gandhi -- Inauguration Address / by John F. Kennedy -- We shall overcome / by Lyndon B. Johnson -- Stanford commencement address / by Steve Jobs -- Worldwide access to education / by Malala Yousafzai -- Other notable influential speeches -- glossary.2 aGrades 4 to 6. 0aSpeeches, addresses, etc., AmericanvJuvenile literature.1 aVentura, Marne,eSelector.08iOnline version:t12 most influential speeches of all timedMankato, MN : 12 Story Library, [2018]z9781621435372w(DLC) 2017007010  aSusanne Bushman; phone: 952-7467867 x 268; email: s.bushman@redlineeditorial.com; bc: m.tupy@redlineeditorial.com01799cam a22003498i 45000010009000000050017000090080041000269060045000679250042001129550097001540100017002510200030002680400023002980420008003210500024003290820016003532450475003692500019008442630009008632640038008723000013009103360026009233370028009493380027009775040051010046500028010557000051010837000027011347000035011617760151011969630102013472049142820180614181122.0180510s2019    nju      b    001 0 eng    a7bcbccorignewd1eecipf20gy-gencatlg0 aacquireb1 shelf copyxpolicy default  brk14 2018-05-10crk14 2018-05-10 telework to subjdrl12 2018-06-14 to Deweywxm06 2018-06-14  a  2018022528  a9781119128618 (hardcover)  aDLCbengerdacDLC  apcc00aTK7867.8b.A38 201900a621.38122300aAdvanced materials for electromagnetic shielding :bfundamentals, properties, and applications /cedited by Maciej Wladyslaw Jaroszewski, Wroclaw University of Science and Technology, Faculty of Electrical Engineering, Wroclaw, Poland, Sabu Thomas, Mahatma Gandhi University, Priyadarshini Hills, Kottayam, Kerala, Ajay V. Rane, Composite Research Group, Durban University of Technology, South Africa and Mahatma Gandhi University, Priyadarshini Hills, Kottayam, Kerala.  aFirst edition.  a1811 1aHoboken, NJ, USA :bWiley,c2019.  apages cm  atextbtxt2rdacontent  aunmediatedbn2rdamedia  avolumebnc2rdacarrier  aIncludes bibliographical references and index. 0aShielding (Electricity)1 aJaroszewski, Maciej Wladyslaw,d1966-eeditor.1 aThomas, Sabu,eeditor.1 aRane, Ajay V.,d1987-eeditor.08iOnline version:tAdvanced materials for electromagnetic shieldingbFirst edition.dHoboken, NJ, USA : Wiley, 2019z9781119128649w(DLC) 2018028981  aJerusha Govindakrishnan; phone: +91-44 43950500; email: jgovindakr@wiley.com; bc: ccopy@wiley.com
requestId:488b23b1-a842-4425-a46a-6c4cd59cc7dd
```

RESPONSE

```
{
    "records": [
        {
            "leader": "02209cam a2200373 i 4500",
            "controlfields": [
                {
                    "tag": "001",
                    "data": "19491849"
                },
                {
                    "tag": "005",
                    "data": "20180102102846.0"
                },
                {
                    "tag": "008",
                    "data": "170213s2018    mnua     b    001 0 eng  "
                }
            ],
            "datafields": [
                {
                    "tag": "906",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "7"
                        },
                        {
                            "identifier": "b",
                            "data": "cbc"
                        },
                        {
                            "identifier": "c",
                            "data": "orignew"
                        },
                        {
                            "identifier": "d",
                            "data": "1"
                        },
                        {
                            "identifier": "e",
                            "data": "ecip"
                        },
                        {
                            "identifier": "f",
                            "data": "20"
                        },
                        {
                            "identifier": "g",
                            "data": "y-gencatlg"
                        }
                    ]
                },
                {
                    "tag": "925",
                    "i1": "0",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "acquire"
                        },
                        {
                            "identifier": "b",
                            "data": "1 shelf copy"
                        },
                        {
                            "identifier": "x",
                            "data": "policy default"
                        }
                    ]
                },
                {
                    "tag": "955",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "b",
                            "data": "xk16 2017-02-13"
                        },
                        {
                            "identifier": "i",
                            "data": "xk16 2017-02-13"
                        },
                        {
                            "identifier": "w",
                            "data": "xk16 2017-02-13"
                        },
                        {
                            "identifier": "a",
                            "data": "xn11 2017-11-30 1 copy rec'd., to CIP ver."
                        },
                        {
                            "identifier": "f",
                            "data": "xk25 2017-01-02 (telework) to CALM"
                        }
                    ]
                },
                {
                    "tag": "010",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "  2016047450"
                        }
                    ]
                },
                {
                    "tag": "020",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "9781632354143 (hardcover)"
                        }
                    ]
                },
                {
                    "tag": "020",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "9781632354853 (softcover)"
                        }
                    ]
                },
                {
                    "tag": "020",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "z",
                            "data": "9781621435372 (ebook)"
                        }
                    ]
                },
                {
                    "tag": "040",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "DLC"
                        },
                        {
                            "identifier": "b",
                            "data": "eng"
                        },
                        {
                            "identifier": "c",
                            "data": "DLC"
                        },
                        {
                            "identifier": "e",
                            "data": "rda"
                        },
                        {
                            "identifier": "d",
                            "data": "DLC"
                        }
                    ]
                },
                {
                    "tag": "042",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "pcc"
                        }
                    ]
                },
                {
                    "tag": "050",
                    "i1": "0",
                    "i2": "0",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "PS662"
                        },
                        {
                            "identifier": "b",
                            "data": ".A13 2018"
                        }
                    ]
                },
                {
                    "tag": "082",
                    "i1": "0",
                    "i2": "0",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "815"
                        },
                        {
                            "identifier": "2",
                            "data": "23"
                        }
                    ]
                },
                {
                    "tag": "245",
                    "i1": "0",
                    "i2": "4",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "The 12 most influential speeches of all time /"
                        },
                        {
                            "identifier": "c",
                            "data": "by Marne Ventura."
                        }
                    ]
                },
                {
                    "tag": "246",
                    "i1": "3",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Twelve most influential speeches of all time"
                        }
                    ]
                },
                {
                    "tag": "264",
                    "i1": "",
                    "i2": "1",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Mankato, MN :"
                        },
                        {
                            "identifier": "b",
                            "data": "12 Story Library,"
                        },
                        {
                            "identifier": "c",
                            "data": "[2018]"
                        }
                    ]
                },
                {
                    "tag": "300",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "32 pages :"
                        },
                        {
                            "identifier": "b",
                            "data": "color illustrations ;"
                        },
                        {
                            "identifier": "c",
                            "data": "24 cm"
                        }
                    ]
                },
                {
                    "tag": "336",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "text"
                        },
                        {
                            "identifier": "b",
                            "data": "txt"
                        },
                        {
                            "identifier": "2",
                            "data": "rdacontent"
                        }
                    ]
                },
                {
                    "tag": "337",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "unmediated"
                        },
                        {
                            "identifier": "b",
                            "data": "n"
                        },
                        {
                            "identifier": "2",
                            "data": "rdamedia"
                        }
                    ]
                },
                {
                    "tag": "338",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "volume"
                        },
                        {
                            "identifier": "b",
                            "data": "nc"
                        },
                        {
                            "identifier": "2",
                            "data": "rdacarrier"
                        }
                    ]
                },
                {
                    "tag": "490",
                    "i1": "0",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "The most influential"
                        }
                    ]
                },
                {
                    "tag": "504",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Includes bibliographical references (page 31) and index."
                        }
                    ]
                },
                {
                    "tag": "505",
                    "i1": "0",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Speech to the troops at Tilbury / by Elizabeth I -- Give me liberty or give me death / by Patrick Henry -- Ain't I a woman? / by Sojourner Truth -- What to the slave is the Fourth of July / by Frederick Douglass -- The Gettysburg Address / by Abraham Lincoln -- Women's rights to the suffrage / by Susan B. Anthony -- Surrender speech / by Chief Joseph -- Do or die / by Mahatma Gandhi -- Inauguration Address / by John F. Kennedy -- We shall overcome / by Lyndon B. Johnson -- Stanford commencement address / by Steve Jobs -- Worldwide access to education / by Malala Yousafzai -- Other notable influential speeches -- glossary."
                        }
                    ]
                },
                {
                    "tag": "521",
                    "i1": "2",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Grades 4 to 6."
                        }
                    ]
                },
                {
                    "tag": "650",
                    "i1": "",
                    "i2": "0",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Speeches, addresses, etc., American"
                        },
                        {
                            "identifier": "v",
                            "data": "Juvenile literature."
                        }
                    ]
                },
                {
                    "tag": "700",
                    "i1": "1",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Ventura, Marne,"
                        },
                        {
                            "identifier": "e",
                            "data": "Selector."
                        }
                    ]
                },
                {
                    "tag": "776",
                    "i1": "0",
                    "i2": "8",
                    "subfields": [
                        {
                            "identifier": "i",
                            "data": "Online version:"
                        },
                        {
                            "identifier": "t",
                            "data": "12 most influential speeches of all time"
                        },
                        {
                            "identifier": "d",
                            "data": "Mankato, MN : 12 Story Library, [2018]"
                        },
                        {
                            "identifier": "z",
                            "data": "9781621435372"
                        },
                        {
                            "identifier": "w",
                            "data": "(DLC) 2017007010"
                        }
                    ]
                },
                {
                    "tag": "963",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Susanne Bushman; phone: 952-7467867 x 268; email: s.bushman@redlineeditorial.com; bc: m.tupy@redlineeditorial.com"
                        }
                    ]
                }
            ]
        },
        {
            "leader": "01799cam a22003498i 4500",
            "controlfields": [
                {
                    "tag": "001",
                    "data": "20491428"
                },
                {
                    "tag": "005",
                    "data": "20180614181122.0"
                },
                {
                    "tag": "008",
                    "data": "180510s2019    nju      b    001 0 eng  "
                }
            ],
            "datafields": [
                {
                    "tag": "906",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "7"
                        },
                        {
                            "identifier": "b",
                            "data": "cbc"
                        },
                        {
                            "identifier": "c",
                            "data": "orignew"
                        },
                        {
                            "identifier": "d",
                            "data": "1"
                        },
                        {
                            "identifier": "e",
                            "data": "ecip"
                        },
                        {
                            "identifier": "f",
                            "data": "20"
                        },
                        {
                            "identifier": "g",
                            "data": "y-gencatlg"
                        }
                    ]
                },
                {
                    "tag": "925",
                    "i1": "0",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "acquire"
                        },
                        {
                            "identifier": "b",
                            "data": "1 shelf copy"
                        },
                        {
                            "identifier": "x",
                            "data": "policy default"
                        }
                    ]
                },
                {
                    "tag": "955",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "b",
                            "data": "rk14 2018-05-10"
                        },
                        {
                            "identifier": "c",
                            "data": "rk14 2018-05-10 telework to subj"
                        },
                        {
                            "identifier": "d",
                            "data": "rl12 2018-06-14 to Dewey"
                        },
                        {
                            "identifier": "w",
                            "data": "xm06 2018-06-14"
                        }
                    ]
                },
                {
                    "tag": "010",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "  2018022528"
                        }
                    ]
                },
                {
                    "tag": "020",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "9781119128618 (hardcover)"
                        }
                    ]
                },
                {
                    "tag": "040",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "DLC"
                        },
                        {
                            "identifier": "b",
                            "data": "eng"
                        },
                        {
                            "identifier": "e",
                            "data": "rda"
                        },
                        {
                            "identifier": "c",
                            "data": "DLC"
                        }
                    ]
                },
                {
                    "tag": "042",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "pcc"
                        }
                    ]
                },
                {
                    "tag": "050",
                    "i1": "0",
                    "i2": "0",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "TK7867.8"
                        },
                        {
                            "identifier": "b",
                            "data": ".A38 2019"
                        }
                    ]
                },
                {
                    "tag": "082",
                    "i1": "0",
                    "i2": "0",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "621.381"
                        },
                        {
                            "identifier": "2",
                            "data": "23"
                        }
                    ]
                },
                {
                    "tag": "245",
                    "i1": "0",
                    "i2": "0",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Advanced materials for electromagnetic shielding :"
                        },
                        {
                            "identifier": "b",
                            "data": "fundamentals, properties, and applications /"
                        },
                        {
                            "identifier": "c",
                            "data": "edited by Maciej Wladyslaw Jaroszewski, Wroclaw University of Science and Technology, Faculty of Electrical Engineering, Wroclaw, Poland, Sabu Thomas, Mahatma Gandhi University, Priyadarshini Hills, Kottayam, Kerala, Ajay V. Rane, Composite Research Group, Durban University of Technology, South Africa and Mahatma Gandhi University, Priyadarshini Hills, Kottayam, Kerala."
                        }
                    ]
                },
                {
                    "tag": "250",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "First edition."
                        }
                    ]
                },
                {
                    "tag": "263",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "1811"
                        }
                    ]
                },
                {
                    "tag": "264",
                    "i1": "",
                    "i2": "1",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Hoboken, NJ, USA :"
                        },
                        {
                            "identifier": "b",
                            "data": "Wiley,"
                        },
                        {
                            "identifier": "c",
                            "data": "2019."
                        }
                    ]
                },
                {
                    "tag": "300",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "pages cm"
                        }
                    ]
                },
                {
                    "tag": "336",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "text"
                        },
                        {
                            "identifier": "b",
                            "data": "txt"
                        },
                        {
                            "identifier": "2",
                            "data": "rdacontent"
                        }
                    ]
                },
                {
                    "tag": "337",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "unmediated"
                        },
                        {
                            "identifier": "b",
                            "data": "n"
                        },
                        {
                            "identifier": "2",
                            "data": "rdamedia"
                        }
                    ]
                },
                {
                    "tag": "338",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "volume"
                        },
                        {
                            "identifier": "b",
                            "data": "nc"
                        },
                        {
                            "identifier": "2",
                            "data": "rdacarrier"
                        }
                    ]
                },
                {
                    "tag": "504",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Includes bibliographical references and index."
                        }
                    ]
                },
                {
                    "tag": "650",
                    "i1": "",
                    "i2": "0",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Shielding (Electricity)"
                        }
                    ]
                },
                {
                    "tag": "700",
                    "i1": "1",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Jaroszewski, Maciej Wladyslaw,"
                        },
                        {
                            "identifier": "d",
                            "data": "1966-"
                        },
                        {
                            "identifier": "e",
                            "data": "editor."
                        }
                    ]
                },
                {
                    "tag": "700",
                    "i1": "1",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Thomas, Sabu,"
                        },
                        {
                            "identifier": "e",
                            "data": "editor."
                        }
                    ]
                },
                {
                    "tag": "700",
                    "i1": "1",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Rane, Ajay V.,"
                        },
                        {
                            "identifier": "d",
                            "data": "1987-"
                        },
                        {
                            "identifier": "e",
                            "data": "editor."
                        }
                    ]
                },
                {
                    "tag": "776",
                    "i1": "0",
                    "i2": "8",
                    "subfields": [
                        {
                            "identifier": "i",
                            "data": "Online version:"
                        },
                        {
                            "identifier": "t",
                            "data": "Advanced materials for electromagnetic shielding"
                        },
                        {
                            "identifier": "b",
                            "data": "First edition."
                        },
                        {
                            "identifier": "d",
                            "data": "Hoboken, NJ, USA : Wiley, 2019"
                        },
                        {
                            "identifier": "z",
                            "data": "9781119128649"
                        },
                        {
                            "identifier": "w",
                            "data": "(DLC) 2018028981"
                        }
                    ]
                },
                {
                    "tag": "963",
                    "i1": "",
                    "i2": "",
                    "subfields": [
                        {
                            "identifier": "a",
                            "data": "Jerusha Govindakrishnan; phone: +91-44 43950500; email: jgovindakr@wiley.com; bc: ccopy@wiley.com"
                        }
                    ]
                }
            ]
        }
    ],
    "requestId": "488b23b1-a842-4425-a46a-6c4cd59cc7dd"
}
```

ERROR CODES

`
400 - BAD REQUEST
`

`
400 - BAD MARC RECORD
`