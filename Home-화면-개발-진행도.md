|                                                                      구상                                                                      |                                                                      개발                                                                      |
| :--------------------------------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------------: |
| <img src="https://user-images.githubusercontent.com/48265129/235349859-ddc0a1a9-a419-4313-8b04-7a0d6e492c5c.png" width="auto" height="500px"/> | <img src="https://user-images.githubusercontent.com/48265129/235349812-aa8757b3-ee8c-4755-a123-8c63a1947503.png" width="auto" height="500px"/> |


* 홈 화면 구조
  * 검색 바
    * core:ui모듈
    * MediSearchbar
  * 최근 검색 목록
    * feature:search 모듈
    * Material Assist Chip 사용
    * Button Chip으로 공통 뷰로 개발, core:ui모듈에 ButtonChip입니다.
     * **클릭 콜백** 등록하여 다음 처리가능
  * 최근 댓글 목록
    * feature:comments 모듈
    * 머티리얼 chip과 Textview구성
    * ButtonChip사용
    * 클릭 콜백 있음
  * 행정 처분 목록
    * feature:penalties 모듈
    * 머티리얼 chip과 Textview구성
    * ButtonChip사용
    * **클릭 콜백** 있음

댓글 목록과 행정 처분 리스트의 아이템은 공통 뷰인 SimpleListView를 사용하고,  
아이템 뷰는 core:ui 모듈에 있습니다.

* 만든 공통 뷰
  * ButtonChip
    * <img  src="https://user-images.githubusercontent.com/48265129/235359755-e7d53653-a4d2-4b75-aa33-37c7e6cdbad2.png">
  * HeaderForElementsView
    * <img src="https://user-images.githubusercontent.com/48265129/235350242-c3f957a6-ccd5-457b-a105-28681f2886ab.png"/>
  * MediSearchbar
      * <img src="https://user-images.githubusercontent.com/48265129/235359800-c17afc05-4e3a-492e-ac0b-ae678fcf5174.png">
  * SimpleListView
     * <img src="https://user-images.githubusercontent.com/48265129/235350548-a5dda294-2594-4234-884c-2c1161cf08de.png"/>
