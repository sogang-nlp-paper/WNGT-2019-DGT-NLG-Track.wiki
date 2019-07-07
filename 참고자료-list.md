last update: June 29 by hwijeen
# 참고 자료 list

WNGT 2019 DGT task 관련 논문, 코드, 기타 자료 정리

***keywords***: RotoWire dataset, data to text, data to document, concept to document, generating text from structured data,


  
## Important

- [RotoWire data link](https://github.com/harvardnlp/boxscore-data)
- [Automatic evaluation code link](https://github.com/ratishsp/data2text-plan-py/blob/master/non_rg_metrics.py)


  
## 직접 관련 논문

- [Wiseman et al., Challenges in Data-to-Document Generation, EMNLP 2017](https://arxiv.org/abs/1707.08052)

  - RotoWire dataset 처음으로 만듦
  - Baseline model: Seq2Seq, Seq2Seq with **copy mechanism**
  - Evaluation 방법 제안
  - [저자 코드](https://github.com/harvardnlp/data2text)는 OpenNMT-lua
    - OpenNMT-py로 따라할 수 있을듯?

  - [이 논문을 레퍼한 논문들...](<https://scholar.google.co.kr/scholar?cites=8565991613457486578&as_sdt=2005&sciodt=0,5&hl=ko>)

- [Puduppully et al., Data-to-text Generation with Content Selection and Planning, AAAI 2019](https://arxiv.org/abs/1809.00582)
  - RotoWire dataset 사용
  - Generation을 select - planning 두 단계로 나눠서 진행

    - Still end-to-end
  - [저자 코드](https://github.com/ratishsp/data2text-plan-py)는 OpenNMT-py에 기반한 것

- [Pudupully et al., Data-to-text Generation with Entity Modeling, ACL 2019(to appear)](https://arxiv.org/abs/1906.03221)


  
## 참고할만 논문

### WikiBio  dataset

Table to text라는 점에서 비슷. 차이점은 input이 table of text라는 것, 정답 길이가 비교적 짧다는 것.

- [Lebret et al., Neural Text Generation from Structured Data with Application to the Biography Domain, EMNLP 2016](https://arxiv.org/abs/1603.07771)

  - WikiBio dataset 처음으로 만듦

- [Liu et al.,  Table-to-text Generation by Structure-aware Seq2seq Learning, AAAI 2018](https://arxiv.org/abs/1711.09724)

  - WikiBio dataset

- [Bao et al., Table-to-text: Describing Table Region with Natural Language, AAAI 2018](<https://arxiv.org/abs/1805.11234>)

  - WikiBio dataset

- [Nema et al., Generating Descriptions from Structured Data Using a Bifocal Attention Mechanism and Gated Orthogonalization, NAACL 2018](<https://www.aclweb.org/anthology/N18-1139>)

  - WikiBio dataset

- [Gehrmann et al., End-to-End Content and Plan Selection for Data-to-Text Generation, INLG 2018](https://www.aclweb.org/anthology/W18-6505)

  - INLG는 ACL anthology에 archive되는 학회이긴 함 듣보 아님
  - E2E NLG라는 dataset
  - Puduppully et al.과 비슷하게 단계를 나누어서 generation하는듯?
  
### 기타
- [Zhang et al., Pretraining-Based Natural Language Generation for Text Summarization, arXiv 2019](https://arxiv.org/abs/1902.09243)
    - BERT를 generation task에 사용하는 논문
    - 아직 arXiv 논문임..
  
- <u>고영중 교수님이 말씀하신 robot journalism</u>

  - 서울대학교 이준환 교수님, [로봇 저널리즘 관련 강연](<https://www.youtube.com/watch?v=xsRk090BQGM>)

    - key event detection(19:42) - 경기 통계에서 필요한 것 뽑아내기 위해

    - 가중치(28:00) - home 혹은 away기준으로 기사를 작성하기 위해서?

      