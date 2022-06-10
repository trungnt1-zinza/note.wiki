## Unit test:
### Common:
* Những thuộc tính được mock hoặc spyOn được dùng ở test case cần được clear hoặc reset để tránh ảnh hưởng đến testcase phía sau
(ví dụ skyOn để đếm số lần call của 1 funtion, v.v.)
* Lưu ý khi dùng fakeTimer: luôn dùng lại jest.useRealTimers() sau khi test xong test case để tránh làm hỏng testcase khác.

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
            handle: jest.fn(),    // mock service này (ví dụ chỉ để dùng chức năng handle) để test cho nhanh cũng như 
hạn chế lỗi phụ thuộc ở trong service được mock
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
* test resize window:
```
        Object.defineProperty(window, 'innerWidth', { writable: true, configurable: true, value: 960 })
        window.dispatchEvent(new Event('resize'))
```

* mock window.URL.createObjectURL:
```
window.URL.createObjectURL = jest.fn().mockReturnValue(objUrl)
```
* SpyOn localStorage
```
spyLocalStorage = jest.spyOn(window.localStorage.__proto__, 'setItem').mockImplementation((_k, v) => {
          value = v
        })
```
* Sử dụng jest timer để tua nhanh thời gian (test các trường hợp setTimeout,setInterval, v.v.):
```
Giả sử cần test chức năng thông báo với các trường hợp sau:
1: nếu là success message thì tự động tắt sau 3s.
2: nếu là error message thì không tự động tắt.
Ta sẽ làm như sau:
B1: sử dụng fakeTimer trước khi bắt đầu mỗi testcase (trước test/it block)
beforeEach(() => {
      jest.useFakeTimers()
      storeConf.state = JSON.parse(JSON.stringify(originState))
      store = new Store(storeConf)
      wrapper = mount(DefaultLayout, {
        store,
        router,
        localVue,
        stubs: {
          'nuxt-link': { template: '<div><slot></slot></div>' },
          nuxt: { template: '<div><slot></slot></div>' },
        },
        mocks: {
          formatTime: jest.fn(),
        },
      })
    })
B2: Trigger sự kiện để bật lên noti message:
      store.commit('setNotification', 'SUCCESS MESSAGE') // thay bằng error message cho trường hợp error.
      store.commit('setNotificationType', 'success')
      await wrapper.vm.$nextTick() // chờ sang nextTick để mount noti vào wrapper.
B3: Kiểm tra sự tồn tại của noti (có tồn tại):
      expect(wrapper.find('.vue-notification-group .notification-content').text()).toBe('SUCCESS MESSAGE') // thay bằng error message cho trường hợp error.
B4: tua thời gian đến thời điểm mong muốn check:
TH1: message sẽ tắt sau 3s cho nên cần tua đến thời điểm sau 3s. Tuy nhiên đối với thư viện vue-notification thìcòn có thời gian
ẩn/hiện message (speed show / hide notifications) là 0.3s/(ẩn|hiện) thì thời gian ta cần tua đến phải là 3+0.3x2=3.6s như code phía dưới
      jest.advanceTimersByTime(3600)
      await wrapper.vm.$nextTick()
TH2: message không bao giờ tắt. Trường hợp này chỉ cần tua đến 1 thời gian tiệm cận vô cực là được:
      jest.advanceTimersByTime(99999999999999999999999)
      await wrapper.vm.$nextTick()
B5: check sự tồn tại của noti sau đó:
TH1: nếu không tồn tại thì testcase pass
TH2: nếu còn tồn tại thì testcase pass
```
* Sử dụng jest timer để cố định ngày cho testcase (ví dụ các trường hợp test ngày cố định, có thể pass vào ngày đang test tuy nhiên 
sẽ fail vào các ngày sau đo):
```
jest.useFakeTimers().setSystemTime(new Date('2022-05-15')) // cố định ngày hệ thống (dùng khi Date.now(), v.v.) là ngày 15/05/2022.
```
* khi test những component sử dụng store.state ở computed cần mock store như sau để k báo lỗi undefined:
```
// sử dụng ở trong component
get siteSettings() {
    return this.$store.state.settings.site
}

// khi test
beforeAll(() => {
      store = new Store(storeConf)
      wrapper = mount(NavForm, {
        store,
        localVue,
        propsData: {},
        mocks: {
          $store: store, // cần khai báo mocks ở đây
        },
        stubs: {},
      })
    })
```
* trigger file input
```
        const fileInput = wrapper.find('input[type=file]')
        const imageFile = { size: 1000, type: 'image/png', name: 'image1.png' } as File // stub file object
        Object.defineProperty(fileInput.element, 'files', { value: [imageFile], writable: true })
        fileInput.trigger('change')
        await wrapper.vm.$nextTick()
```
*  trigger su kien click