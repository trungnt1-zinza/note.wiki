## Unit test:
### NestJs:
* Block chung để chạy module test:
```
  beforeAll(async () => {
    mockRepo = new MockRepository()
    jest.spyOn(siteInfoMap, 'get').mockReturnValue({ id: 1 }) // spyOn cho this.siteId. Trả về siteId mặc định là 1
    jest.spyOn(typeorm as any, 'getConnection').mockReturnValue(mockRepo.metadata.connection)
    module = await Test.createTestingModule({
      providers: [
        {
          provide: ExportService, // là những service được Inject vào service đang được test
          useValue: {
            handle: jest.fn(),    // mock service này (ví dụ chỉ để dùng chức năng handle) để test cho nhanh cũng như hạn chế lỗi phụ thuộc ở trong service được mock
          },
        },
        {
          provide: ImageService,
          useValue: {
            getImage: jest.fn(),
          },
        },
        JobService,
        {
          provide: getRepositoryToken(JobEntity),  // mock this.repo
          useClass: MockRepository,
          useValue: mockRepo,
        },
        {
          provide: REQUEST, // mock this.request
          useValue: { headers: { domain: '' }, user: { id: 1, role: 1, department_id: 1 } }, // sửa đổi thông tin user request ở đây
        },
      ],
    }).compile()
    request = await module.get(REQUEST)
    jobService = await module.get(JobService)
    imageService = await module.get(ImageService)
    exportService = await module.get(ExportService)
  })
```
* SpyOn cho thuộc tính private (dưới ví dụ thuộc tính _**getOneOrFailCustom**_ là **private**):
```
jest.spyOn((jobService as any).__proto__, 'getOneOrFailCustom').mockResolvedValue(currentJob)
```
* Test cho trường hợp throw exception:
```
        try {
          await jobService.duplicateOne(1)
        } catch (e) {
          expect(e.response.message).toBe('自身が所属していない部門と紐付いてる原稿を操作できません')
        }
```
* SpyOn tuần tự cho những function được gọi nhiều lần trong cùng 1 test case:
```
      jest.spyOn(mockRepo.repository, 'findOne') // findOne được gọi nhiều lần
          .mockResolvedValueOnce({}) // Lần đầu được gọi 
          .mockResolvedValueOnce({ ats_flag: false }) // lần 2
          .mockResolvedValue({ filter_department_display: 1 }) // Các lần gọi còn lại
```
* Mock **Environment variables**
```
  process.env = Object.assign(process.env, {
        ENTRY_EXPORT_LIMIT: '5000',
      })
```
* Mock csv lib đồng thời spyOn để thay đổi giá trị mock cho nhiều testcase
```
// mock lib
const mCsv = {
  on: jest.fn(),
  fromString: jest
    .fn()
    .mockImplementation(() => {
      return [csvHeader]
    })
    .mockImplementation(() => jsonCsv),
}
jest.mock('csvtojson', () => {
  return jest.fn(() => mCsv)
})
// end mock

// SpyOn trong testcase để thay đổi giá trị đã mock
jest.spyOn(mCsv, 'fromString').mockResolvedValue([{}]).mockResolvedValue(csvJsonError)
// end spyOn
```

### Nuxtjs:
